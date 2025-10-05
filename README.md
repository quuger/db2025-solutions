# Лабороторная работа 4

## Задание 1

### 1
```sql
SELECT 
    orderid,
    COUNT(*) FILTER (WHERE discount > 0) AS discounted_products_count
FROM "Sales"."OrderDetails"
GROUP BY orderid;
```

### 2
```sql
SELECT 
    s.companyname,
    c.categoryname,
    COUNT(p.productid) as product_count,
    AVG(p.unitprice) as avg_price,
    MAX(p.unitprice) as max_price,
    MIN(p.unitprice) as min_price
FROM "Production"."Suppliers" s
JOIN "Production"."Products" p ON s.supplierid = p.supplierid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
GROUP BY s.companyname, c.categoryname
HAVING COUNT(p.productid) > 2;
```

### 3
```sql
SELECT 
    c.companyname AS "Клиент",
    EXTRACT(YEAR FROM o.orderdate) AS "Год",
    COUNT(DISTINCT o.orderid) AS "Всего Заказов за год",
    SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) AS "Общая сумма",
    COUNT(DISTINCT od.productid) AS "Кол-во уникальных продуктов",
    COUNT(*) FILTER (WHERE od.discount > 0) AS "Продуктов со скидкой"
FROM "Sales"."Customers" c
JOIN "Sales"."Orders" o ON c.custid = o.custid
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
WHERE EXTRACT(YEAR FROM o.orderdate) = 2006
GROUP BY c.companyname, EXTRACT(YEAR FROM o.orderdate)
ORDER BY "Общая сумма" DESC
LIMIT 5;
```

### 4

#### a
```sql
SELECT 
    COALESCE(c.country, 'Все страны') AS "Страна",
    COALESCE(c.city, 'Все города') AS "Город",
    COUNT(o.orderid) AS "Количество заказов"
FROM "Sales"."Customers" c
JOIN "Sales"."Orders" o ON c.custid = o.custid
GROUP BY GROUPING SETS (
    (c.country),
    (c.city),
    ()
)
ORDER BY 
    GROUPING(c.country), 
    GROUPING(c.city),
    c.country, 
    c.city;
```

#### b
```sql
SELECT 
    COALESCE(c.country, 'Все страны') AS "Страна",
    COALESCE(c.city, 'Все города') AS "Город",
    COUNT(o.orderid) AS "Количество заказов"
FROM "Sales"."Customers" c
JOIN "Sales"."Orders" o ON c.custid = o.custid
GROUP BY CUBE (c.country, c.city)
ORDER BY 
    GROUPING(c.country), 
    GROUPING(c.city),
    c.country, 
    c.city;
```


### 5
```sql
SELECT 
    c.companyname AS "Заказчик",
    c.country || ', ' || c.city AS "Адрес клиента", 
    o.shipcountry || ', ' || o.shipcity AS "Адрес доставки",
    SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) AS "Сумма заказов с учетом скидки"
FROM "Sales"."Customers" c
JOIN "Sales"."Orders" o ON c.custid = o.custid
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
WHERE 
    c.country IN ('Brazil', 'Canada')
    AND EXTRACT(YEAR FROM o.orderdate) = 2007
    AND EXTRACT(MONTH FROM o.orderdate) BETWEEN 3 AND 5
    AND c.country = o.shipcountry
    AND c.city = o.shipcity
GROUP BY 
    c.companyname, 
    c.country, 
    c.city, 
    o.shipcountry, 
    o.shipcity
ORDER BY "Сумма заказов с учетом скидки" DESC;
```

## Задание 2

### 1
```sql
SELECT 
    c.companyname AS "client",
    o.orderid AS "order",
    p.productname AS "product",
    od.unitprice AS "price",
    od.qty AS "qty",
    (od.qty * (od.unitprice::numeric * (1 - od.discount))) AS "Line Total",
    SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) OVER (PARTITION BY o.orderid) AS "OrderTotal",
    RANK() OVER (PARTITION BY o.orderid ORDER BY (od.qty * (od.unitprice::numeric * (1 - od.discount))) DESC) AS "Line Rank"
FROM "Sales"."Customers" c
JOIN "Sales"."Orders" o ON c.custid = o.custid
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
WHERE 
    EXTRACT(YEAR FROM o.orderdate) = 2006
    AND EXTRACT(MONTH FROM o.orderdate) = 9
ORDER BY 
    o.orderid,
    "Line Total" DESC;
```

### 2
```sql
WITH CustomerTotals AS (
    SELECT 
        c.custid,
        c.companyname,
        c.country,
        SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) AS "Order Total",
        RANK() OVER (PARTITION BY c.country ORDER BY SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) DESC) AS "Rank"
    FROM "Sales"."Customers" c
    JOIN "Sales"."Orders" o ON c.custid = o.custid
    JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
    GROUP BY c.custid, c.companyname, c.country
)
SELECT 
    custid,
    companyname,
    country,
    "Order Total",
    "Rank"
FROM CustomerTotals
WHERE "Rank" <= 2
ORDER BY country, "Rank";
```

### 3
```sql
SELECT 
    p.productname,
    p.unitprice,
    COUNT(od.orderid) AS qty,
    RANK() OVER (ORDER BY COUNT(od.orderid) DESC) AS rank
FROM "Production"."Products" p
LEFT JOIN "Sales"."OrderDetails" od ON p.productid = od.productid
GROUP BY p.productid, p.productname, p.unitprice
ORDER BY rank, p.productname;
```

### 4
```sql
SELECT 
    o.custid,
    o.orderid,
    o.orderdate,
    COALESCE(SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))), 0) AS val,
    COALESCE(LAG(SUM(od.qty * (od.unitprice::numeric * (1 - od.discount)))) OVER (PARTITION BY o.custid ORDER BY o.orderdate), 0) AS prevval,
    COALESCE(SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) - 
             LAG(SUM(od.qty * (od.unitprice::numeric * (1 - od.discount)))) OVER (PARTITION BY o.custid ORDER BY o.orderdate), 0) AS diffprev
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
GROUP BY o.custid, o.orderid, o.orderdate
ORDER BY o.custid, o.orderdate;
```

### 5
```sql
SELECT 
    o.custid,
    o.orderid,
    o.orderdate,
    SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) AS val,
    ROUND(
        (SUM(od.qty * (od.unitprice::numeric * (1 - od.discount))) / 
         SUM(SUM(od.qty * (od.unitprice::numeric * (1 - od.discount)))) OVER (PARTITION BY o.custid)
        ) * 100, 2
    ) AS percoftotalcust,
    SUM(SUM(od.qty * (od.unitprice::numeric * (1 - od.discount)))) OVER (
        PARTITION BY o.custid 
        ORDER BY o.orderdate 
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS runval
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
GROUP BY o.custid, o.orderid, o.orderdate
ORDER BY o.custid, o.orderdate;
```

### 6
```sql
SELECT 
    TO_CHAR(orderdate, 'Month') AS monthname,
    SUM("OrderTotal") AS total,
    ROUND(AVG(SUM("OrderTotal")) OVER (
        ORDER BY EXTRACT(MONTH FROM orderdate)
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ), 2) AS avglast3month,
    SUM(SUM("OrderTotal")) OVER (
        ORDER BY EXTRACT(MONTH FROM orderdate)
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS ytdval
FROM "public"."OrderValues"
WHERE EXTRACT(YEAR FROM orderdate) = 2007
GROUP BY EXTRACT(MONTH FROM orderdate), TO_CHAR(orderdate, 'Month')
ORDER BY EXTRACT(MONTH FROM orderdate);
```

### 7
```sql
SELECT 
    e.firstname || ' ' || e.lastname AS "FIO",
    EXTRACT(YEAR FROM ov.orderdate) AS "Year",
    EXTRACT(MONTH FROM ov.orderdate) AS "Month",
    SUM(ov."OrderTotal") AS "Total by Month",
    SUM(SUM(ov."OrderTotal")) OVER (PARTITION BY e.empid, EXTRACT(YEAR FROM ov.orderdate)) AS "Total by Year",
    SUM(SUM(ov."OrderTotal")) OVER (
        PARTITION BY e.empid, EXTRACT(YEAR FROM ov.orderdate) 
        ORDER BY EXTRACT(MONTH FROM ov.orderdate)
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS "Running Total",
    SUM(SUM(ov."OrderTotal")) OVER (PARTITION BY e.empid) AS "Total by Emp"
FROM "public"."OrderValues" ov
JOIN "HR"."Employees" e ON ov.empid = e.empid
GROUP BY e.empid, e.firstname, e.lastname, EXTRACT(YEAR FROM ov.orderdate), EXTRACT(MONTH FROM ov.orderdate)
ORDER BY "FIO", "Year", "Month";
```
