# Расширенные возможности SQL

Гиреев Микаил · MySQL 8.0 · Sakila

## 1. Магазины с более чем 300 покупателями

Сначала считаю покупателей по магазинам. Так при соединении с несколькими сотрудниками число клиентов не увеличится. Город определяю по адресу магазина.

```sql
SELECT s.store_id, e.last_name, e.first_name, c.city, n.customers
FROM store AS s
JOIN (
    SELECT store_id, COUNT(*) AS customers
    FROM customer
    GROUP BY store_id
    HAVING COUNT(*) > 300
) AS n ON n.store_id = s.store_id
JOIN staff AS e ON e.store_id = s.store_id
JOIN address AS a ON a.address_id = s.address_id
JOIN city AS c ON c.city_id = a.city_id
ORDER BY s.store_id, e.staff_id;
```

## 2. Фильмы длиннее среднего

```sql
SELECT COUNT(*) AS films_above_average
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```

## 3. Месяц с максимальной выручкой

Платежи учитываю по дате оплаты, аренды по дате выдачи. Год входит в ключ месяца. Если выручка совпала, запрос вернёт все месяцы с максимумом.

```sql
WITH revenue AS (
    SELECT EXTRACT(YEAR_MONTH FROM payment_date) AS ym,
           SUM(amount) AS total
    FROM payment
    GROUP BY EXTRACT(YEAR_MONTH FROM payment_date)
), rentals AS (
    SELECT EXTRACT(YEAR_MONTH FROM rental_date) AS ym,
           COUNT(*) AS qty
    FROM rental
    GROUP BY EXTRACT(YEAR_MONTH FROM rental_date)
)
SELECT p.ym, p.total, COALESCE(r.qty, 0) AS rental_count
FROM revenue AS p
LEFT JOIN rentals AS r ON r.ym = p.ym
WHERE p.total = (SELECT MAX(total) FROM revenue)
ORDER BY p.ym;
```

## 4. Премии

За одну продажу принимаю одну запись об оплате. При ровно 8000 продаж премии нет.

```sql
SELECT s.staff_id, s.last_name, s.first_name,
       COUNT(p.payment_id) AS sales,
       CASE WHEN COUNT(p.payment_id) > 8000
            THEN 'Да' ELSE 'Нет' END AS `Премия`
FROM staff AS s
LEFT JOIN payment AS p ON p.staff_id = s.staff_id
GROUP BY s.staff_id, s.last_name, s.first_name
ORDER BY s.staff_id;
```

## 5. Фильмы без аренд

Проверяю все экземпляры фильма. В выборку попадут и фильмы, для которых в инвентаре нет ни одной копии.

```sql
SELECT f.film_id, f.title
FROM film AS f
WHERE NOT EXISTS (
    SELECT 1
    FROM inventory AS i
    JOIN rental AS r ON r.inventory_id = i.inventory_id
    WHERE i.film_id = f.film_id
)
ORDER BY f.title, f.film_id;
```
