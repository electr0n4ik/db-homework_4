# Домашнее задание «SQL. Часть 2» — Егоян Андрей Владимирович

## Решение

### Задание 1

Одним запросом найти магазин с > 300 покупателей и вывести:

- Фамилия и имя сотрудника (беру менеджера магазина);
- Город магазина;
- Кол-во покупателей, закреплённых за этим магазином.

```sql
SELECT
  s.last_name   AS staff_last_name,
  s.first_name  AS staff_first_name,
  c.city        AS store_city,
  COUNT(cu.customer_id) AS customers_count
FROM store st
JOIN staff s      ON s.staff_id = st.manager_staff_id
JOIN address a    ON a.address_id = st.address_id
JOIN city c       ON c.city_id = a.city_id
JOIN customer cu  ON cu.store_id = st.store_id AND cu.active = 1
GROUP BY st.store_id, s.last_name, s.first_name, c.city
HAVING COUNT(cu.customer_id) > 300;
```

Ответ:

Hillyer Mike Lethbridge 318

### Задание 2

Сколько фильмов длиннее средней продолжительности всех фильмов.

```sql
SELECT COUNT(*) AS films_above_avg
FROM film
WHERE length > (SELECT AVG(length) FROM film);
```

Ответ:

489

### Задание 3

За какой месяц получена наибольшая сумма платежей + добавить кол-во аренд за этот месяц.

```sql
SELECT
  p.ym AS year_month,
  p.total_amount,
  (
    SELECT COUNT(*)
    FROM rental r
    WHERE DATE_FORMAT(r.rental_date, '%Y-%m') = p.ym
  ) AS rentals_count
FROM (
  SELECT
    DATE_FORMAT(payment_date, '%Y-%m') AS ym,
    SUM(amount) AS total_amount
  FROM payment
  GROUP BY ym
  ORDER BY total_amount DESC
  LIMIT 1
) AS p;
```

Ответ:

2005-07 28368.91 6709

### Задание 4\* (опционально)

Посчитать количество «продаж» по каждому продавцу (беру сотрудников `staff`, продажи — это записи в `payment`). Добавить вычисляемую колонку «Премия»: «Да», если количество продаж > 8000, иначе «Нет».

```sql
SELECT
  s.staff_id,
  s.first_name,
  s.last_name,
  COUNT(p.payment_id) AS sales_count,
  CASE
    WHEN COUNT(p.payment_id) > 8000 THEN 'Да'
    ELSE 'Нет'
  END AS `Премия`
FROM staff s
LEFT JOIN payment p ON p.staff_id = s.staff_id
GROUP BY s.staff_id, s.first_name, s.last_name
ORDER BY sales_count DESC;
```

Ответ:

1 Mike Hillyer 8054 Да
2 Jon Stephens 7990 Нет

