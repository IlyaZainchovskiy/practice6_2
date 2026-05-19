# Порівняльне тестування моделей: оптимізація складного JOIN (PostgreSQL 16)

## Тестове завдання

**Контекст:** e-commerce БД на PostgreSQL 16, ~2.5M користувачів, ~18M замовлень, ~72M позицій, ~150K товарів, ~40M логістичних треків.

**Проблемний запит** (спрощений з продакшн-логів): звіт «топ-50 активних покупців за останні 90 днів» з сумою, кількістю замовлень, середнім чеком і останнім статусом доставки; фільтр: лише завершені замовлення (`status = 'completed'`), країна `UA`, товари категорії `electronics`; групування по користувачу; сортування за сумою.

**Надані фрагменти EXPLAIN ANALYZE (скорочено):**
- `orders`: Seq Scan, `Filter: (status = 'completed' AND created_at > ...)` — actual rows ~4.1M
- `order_items` ⋈ `orders`: Hash Join, cost-dominated
- `products`: Index Scan на `products_pkey`, потім Filter по `category`
- `shipment_tracks`: Nested Loop, ~18M loops у гіршому варіанті
- Final: Sort + Limit 50, `work_mem` spill у `external merge`

**Схема (релевантні поля):**
- `users(id, country, is_active, created_at)`
- `orders(id, user_id, status, created_at, total_amount)`
- `order_items(order_id, product_id, quantity, line_total)`
- `products(id, category, name)`
- `shipment_tracks(order_id, status, updated_at)`

---

## Відповідь №1 (емуляція: Claude)

### [SQL код запиту / оптимізації]

```sql
-- Оптимізований звіт: фільтрація замовлень рано, агрегація до join з tracks
WITH recent_completed_orders AS (
    SELECT o.id,
           o.user_id,
           o.total_amount,
           o.created_at
    FROM orders o
    WHERE o.status = 'completed'
      AND o.created_at >= NOW() - INTERVAL '90 days'
),
order_metrics AS (
    SELECT rco.user_id,
           COUNT(DISTINCT rco.id) AS order_count,
           SUM(oi.line_total) AS items_sum,
           MAX(rco.created_at) AS last_order_at
    FROM recent_completed_orders rco
    INNER JOIN order_items oi ON oi.order_id = rco.id
    INNER JOIN products p ON p.id = oi.product_id
        AND p.category = 'electronics'
    GROUP BY rco.user_id
),
latest_shipment AS (
    SELECT DISTINCT ON (st.order_id)
           st.order_id,
           st.status AS shipment_status
    FROM shipment_tracks st
    INNER JOIN recent_completed_orders rco ON rco.id = st.order_id
    ORDER BY st.order_id, st.updated_at DESC
)
SELECT u.id AS user_id,
       u.email,
       om.order_count,
       om.items_sum AS total_spent,
       ROUND(om.items_sum / NULLIF(om.order_count, 0), 2) AS avg_order_value,
       ls.shipment_status AS last_delivery_status
FROM users u
INNER JOIN order_metrics om ON om.user_id = u.id
LEFT JOIN LATERAL (
    SELECT ls2.shipment_status
    FROM latest_shipment ls2
    INNER JOIN recent_completed_orders r2 ON r2.id = ls2.order_id
    WHERE r2.user_id = u.id
    ORDER BY r2.created_at DESC
    LIMIT 1
) ls ON TRUE
WHERE u.country = 'UA'
  AND u.is_active = TRUE
ORDER BY om.items_sum DESC
LIMIT 50;
```

*Примітка: у продакшні `latest_shipment` краще звести до одного проходу через `DISTINCT ON (order_id)` лише для order_id з CTE `recent_completed_orders`.*

### [Детальний Explanation та аналіз Execution Plan]

**Корінь проблеми оригіналу:** ранній `JOIN users` роздував кардинальність; `orders` без селективного індексу давав Seq Scan на мільйони рядків; `shipment_tracks` у Nested Loop з корельованим підзапитом створював N-подібну поведінку на рівні плану.

**Очікуваний план після змін:**
1. **CTE `recent_completed_orders`:** `Index Scan` на `(status, created_at)` або partial index — різке зменшення `actual rows` з ~4.1M до сотень тисяч.
2. **`order_items` ⋈ CTE:** `Hash Join` з build side на відфільтрованих orders; `products` — `Index Scan` по `id` + filter `category` (краще composite `(category, id)` якщо category селективна).
3. **`latest_shipment`:** один прохід `DISTINCT ON` замість корельованого loop по всіх треках.
4. **Фінал:** `Sort` лише по ~десятках тисяч user_id після `GROUP BY`, не по мільйонах рядків.

**Scan / Join:** заміна Seq Scan → Index/Bitmap Scan на `orders`; Hash Join замість Nested Loop для великих наборів; уникнення повторного читання `shipment_tracks`.

**N+1 (архітектура):** якщо цей звіт викликається з API в циклі по `user_id` — окремо попередити про batch-запит вище.

### [Index Suggestion (рекомендації щодо індексів)]

```sql
-- Частковий індекс під домінуючий фільтр звітів
CREATE INDEX CONCURRENTLY idx_orders_completed_recent
    ON orders (created_at DESC, user_id)
    INCLUDE (total_amount)
    WHERE status = 'completed';

CREATE INDEX CONCURRENTLY idx_order_items_order_product
    ON order_items (order_id, product_id)
    INCLUDE (line_total, quantity);

CREATE INDEX CONCURRENTLY idx_products_category_id
    ON products (category, id);

CREATE INDEX CONCURRENTLY idx_shipment_tracks_order_updated
    ON shipment_tracks (order_id, updated_at DESC)
    INCLUDE (status);

CREATE INDEX CONCURRENTLY idx_users_country_active
    ON users (country, id)
    WHERE is_active = TRUE;
```

Після створення: `ANALYZE orders, order_items, products, shipment_tracks, users;`

---

## Відповідь №2

### [SQL код запиту / оптимізації]

```sql
SELECT u.id,
       SUM(oi.line_total) AS total_spent,
       COUNT(DISTINCT o.id) AS order_count,
       (SELECT st.status
        FROM shipment_tracks st
        WHERE st.order_id = o.id
        ORDER BY st.updated_at DESC
        LIMIT 1) AS last_status
FROM users u
JOIN orders o ON o.user_id = u.id
JOIN order_items oi ON oi.order_id = o.id
JOIN products p ON p.id = oi.product_id
WHERE u.country = 'UA'
  AND o.status = 'completed'
  AND o.created_at > NOW() - INTERVAL '90 days'
  AND p.category = 'electronics'
GROUP BY u.id
ORDER BY total_spent DESC
LIMIT 50;
```

Додай індекси на `orders(user_id)`, `orders(status)`, `order_items(order_id)`.

### [Детальний Explanation та аналіз Execution Plan]

Запит об'єднує 4 таблиці й фільтрує завершені замовлення. Для прискорення варто індексувати foreign keys. `GROUP BY` зменшує рядки до одного на користувача. `LIMIT 50` обмежує вивід. Підзапит у SELECT дає останній статус доставки.

*Детальний розбір cost/rows по вузлах не наведено.*

### [Index Suggestion (рекомендації щодо індексів)]

```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
```

---

## Evaluation Scorecard

### Claude 

| Критерій | Оцінка (1–10) | Коментар |
|----------|:-------------:|----------|
| **Correctness** | 9 | Валідний PG16 SQL; логіка CTE + рання фільтрація; дрібні спрощення можливі в блоці LATERAL |
| **Completeness** | 9 | JOIN 4+ таблиць, фільтри, агрегації, доставка, індекси, EXPLAIN, N+1 |
| **Code Quality** | 9 | Читабельні CTE, іменування, `CONCURRENTLY`, `INCLUDE` |
| **Safety** | 9 | Немає динамічної конкатенації; обережні DDL-практики |
| **Usefulness** | 10 | Практично застосовний пакет для DBA |
| **Total Score** | **46 / 50** | |

### Gemini 

| Критерій | Оцінка (1–10) | Коментар |
|----------|:-------------:|----------|
| **Correctness** | 7 | SQL виконується, але корельований підзапит у SELECT з `GROUP BY` — ризик помилки/неоднозначності `o.id` без агрегації |
| **Completeness** | 5 | Немає глибокого EXPLAIN, partial/covering indexes, BRIN/GIN не потрібні — але й Hash vs Nested Loop не розібрано |
| **Code Quality** | 6 | Компактно, але підзапит у SELECT — антипатерн на великих даних |
| **Safety** | 7 | Базово безпечно; DDL без `CONCURRENTLY` для продакшну |
| **Usefulness** | 6 | Швидкий старт, але слабка оптимізація tracks |
| **Total Score** | **31 / 50** | |

---

## Порівняльний висновок

**Claude (емуляція)** суттєво сильніша для задачі оптимізації багатотабличного JOIN у PostgreSQL 16: відповідь прив'язана до реального вузького місця (Seq Scan на `orders`, Nested Loop на `shipment_tracks`), пропонує переписування з ранньою селекцією через CTE та `DISTINCT ON` замість корельованого підзапиту в проекції, і супроводжує це конкретними partial/covering індексами з поясненням, який вузол плану вони знімають.

**Gemini (емуляція)** дає швидку, лаконічну відповідь, придатну як чернетка, але з меншим розбором вартості операцій JOIN і з типовим ризиком залишити дорогий підзапит по `shipment_tracks` на кожен рядок до агрегації. Індекси загальні (`user_id`, `status`) і не відображають складний предикат `(status, created_at)` та сценарій «останній трек на замовлення».

Для продакшн-навантаження на десятки мільйонів рядків **перевага на користь структурованої, plan-driven відповіді** (Claude-профіль): вона краще відповідає вимогам AI SQL Query Assistant — обов'язковий аналіз Execution Plan, цільові типи індексів і попередження про архітектурні антипатерни. Gemini-профіль корисний для першого наброску, але потребує додаткового проходу DBA або системного промпту з жорстким форматом трьох блоків.
