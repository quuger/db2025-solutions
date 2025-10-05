# Домашняя работа 3

## Задание 1

### 1
```sql
SELECT * FROM (
    SELECT "Customer", orderid, "Month-Year"
    FROM (
        SELECT 
            c.companyname AS "Customer",
            o.orderid,
            TO_CHAR(o.orderdate, 'MM-YYYY') AS "Month-Year",
            o.orderdate,
            ROW_NUMBER() OVER (ORDER BY o.orderdate ASC) as first_rank
        FROM "Sales"."Orders" o
        JOIN "Sales"."Customers" c ON o.custid = c.custid
        WHERE o.custid = 1
    ) AS FirstOrders
    WHERE first_rank <= 2

    UNION ALL

    SELECT "Customer", orderid, "Month-Year"
    FROM (
        SELECT 
            c.companyname AS "Customer",
            o.orderid,
            TO_CHAR(o.orderdate, 'MM-YYYY') AS "Month-Year",
            o.orderdate,
            ROW_NUMBER() OVER (ORDER BY o.orderdate DESC) as last_rank
        FROM "Sales"."Orders" o
        JOIN "Sales"."Customers" c ON o.custid = c.custid
        WHERE o.custid = 1
    ) AS LastOrders
    WHERE last_rank <= 2
) AS CombinedResults
ORDER BY 
    TO_DATE("Month-Year", 'MM-YYYY');
```

### 2
```sql
SELECT 
    s.companyname AS "Supplier",
    p.productname AS "Product",
    p.unitprice AS "Price",
    c.categoryname AS "Category"
FROM (
    SELECT 
        p.*,
        ROW_NUMBER() OVER (PARTITION BY p.supplierid ORDER BY p.unitprice ASC) as price_rank
    FROM "Production"."Products" p
    WHERE p.supplierid IN (2, 5, 15, 25)
) p
JOIN "Production"."Suppliers" s ON p.supplierid = s.supplierid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE p.price_rank <= 2
ORDER BY c.categoryname, p.unitprice DESC;
```

### 3
#### a
```sql
SELECT DISTINCT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid = 1

EXCEPT

SELECT DISTINCT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid IN (2, 3);
```

#### b
```sql
SELECT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid = 2

INTERSECT

SELECT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid = 3

INTERSECT

SELECT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid = 14;
```

### 4

#### a
```sql
SELECT DISTINCT
    empid,
    custid
FROM "Sales"."Orders"
WHERE EXTRACT(YEAR FROM orderdate) = 2008

EXCEPT

SELECT DISTINCT
    empid,
    custid
FROM "Sales"."Orders"
WHERE EXTRACT(YEAR FROM orderdate) = 2007;
```

#### b
```sql
SELECT DISTINCT
    empid,
    custid
FROM "Sales"."Orders"
WHERE EXTRACT(YEAR FROM orderdate) = 2008

INTERSECT

SELECT DISTINCT
    empid,
    custid
FROM "Sales"."Orders"
WHERE EXTRACT(YEAR FROM orderdate) = 2007;
```

## Задание 2

### 1
```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT DISTINCT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid = 1

EXCEPT

SELECT DISTINCT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Sales"."Orders" o
JOIN "Sales"."OrderDetails" od ON o.orderid = od.orderid
JOIN "Production"."Products" p ON od.productid = p.productid
JOIN "Production"."Categories" c ON p.categoryid = c.categoryid
WHERE o.custid IN (2, 3);
```

```sql
SetOp Except (cost=144.53..144.98 rows=16 width=178) (actual time=0.496..0.508 rows=10 loops=1)
  Buffers: shared hit=99
  ->  Sort (cost=144.53..144.64 rows=45 width=178) (actual time=0.493..0.499 rows=34 loops=1)
        Sort Key: "*SELECT* 1".productname, "*SELECT* 1".unitprice, "*SELECT* 1".categoryname
        Sort Method: quicksort  Memory: 27kB
        Buffers: shared hit=99
        ->  Append (cost=62.33..143.30 rows=45 width=178) (actual time=0.232..0.441 rows=34 loops=1)
              Buffers: shared hit=99
              ->  Subquery Scan on "*SELECT* 1" (cost=62.33..62.65 rows=16 width=73) (actual time=0.232..0.241 rows=11 loops=1)
                    Buffers: shared hit=57
                    ->  Unique (cost=62.33..62.49 rows=16 width=69) (actual time=0.230..0.237 rows=11 loops=1)
                          Buffers: shared hit=57
                          ->  Sort (cost=62.33..62.37 rows=16 width=69) (actual time=0.229..0.231 rows=12 loops=1)
                                Sort Key: p.productname, p.unitprice, c.categoryname
                                Sort Method: quicksort  Memory: 25kB
                                Buffers: shared hit=57
                                ->  Hash Join (cost=1.63..62.01 rows=16 width=69) (actual time=0.090..0.187 rows=12 loops=1)
                                      Hash Cond: (p.categoryid = c.categoryid)
                                      Buffers: shared hit=57
                                      ->  Nested Loop (cost=0.42..60.74 rows=16 width=25) (actual time=0.074..0.166 rows=12 loops=1)
                                            Buffers: shared hit=56
                                            ->  Nested Loop (cost=0.28..58.09 rows=16 width=4) (actual time=0.070..0.120 rows=12 loops=1)
                                                  Buffers: shared hit=32
                                                  ->  Seq Scan on "Orders" o (cost=0.00..24.38 rows=6 width=4) (actual time=0.061..0.088 rows=6 loops=1)
                                                        Filter: (custid = 1)
                                                        Rows Removed by Filter: 824
                                                        Buffers: shared hit=14
                                                  ->  Index Only Scan using pk_od on "OrderDetails" od (cost=0.28..5.59 rows=3 width=8) (actual time=0.004..0.005 rows=2 loops=6)
                                                        Index Cond: (orderid = o.orderid)
                                                        Heap Fetches: 9
                                                        Buffers: shared hit=18
                                            ->  Index Scan using "PK_Products" on "Products" p (cost=0.14..0.17 rows=1 width=29) (actual time=0.003..0.003 rows=1 loops=12)
                                                  Index Cond: (productid = od.productid)
                                                  Buffers: shared hit=24
                                      ->  Hash (cost=1.09..1.09 rows=9 width=52) (actual time=0.010..0.011 rows=9 loops=1)
                                            Buckets: 1024  Batches: 1  Memory Usage: 9kB
                                            Buffers: shared hit=1
                                            ->  Seq Scan on "Categories" c (cost=0.00..1.09 rows=9 width=52) (actual time=0.004..0.006 rows=9 loops=1)
                                                  Buffers: shared hit=1
              ->  Subquery Scan on "*SELECT* 2" (cost=79.84..80.42 rows=29 width=73) (actual time=0.186..0.196 rows=23 loops=1)
                    Buffers: shared hit=42
                    ->  Unique (cost=79.84..80.13 rows=29 width=69) (actual time=0.185..0.192 rows=23 loops=1)
                          Buffers: shared hit=42
                          ->  Sort (cost=79.84..79.91 rows=29 width=69) (actual time=0.185..0.187 rows=27 loops=1)
                                Sort Key: p_1.productname, p_1.unitprice, c_1.categoryname
                                Sort Method: quicksort  Memory: 26kB
                                Buffers: shared hit=42
                                ->  Hash Join (cost=4.24..79.14 rows=29 width=69) (actual time=0.093..0.170 rows=27 loops=1)
                                      Hash Cond: (p_1.categoryid = c_1.categoryid)
                                      Buffers: shared hit=42
                                      ->  Hash Join (cost=3.04..77.83 rows=29 width=25) (actual time=0.079..0.150 rows=27 loops=1)
                                            Hash Cond: (od_1.productid = p_1.productid)
                                            Buffers: shared hit=41
                                            ->  Nested Loop (cost=0.28..74.99 rows=29 width=4) (actual time=0.042..0.106 rows=27 loops=1)
                                                  Buffers: shared hit=40
                                                  ->  Seq Scan on "Orders" o_1 (cost=0.00..24.38 rows=11 width=4) (actual time=0.035..0.075 rows=11 loops=1)
                                                        Filter: (custid = ANY ('{2,3}'::integer[]))
                                                        Rows Removed by Filter: 819
                                                        Buffers: shared hit=14
                                                  ->  Index Only Scan using pk_od on "OrderDetails" od_1 (cost=0.28..4.57 rows=3 width=8) (actual time=0.002..0.002 rows=2 loops=11)
                                                        Index Cond: (orderid = o_1.orderid)
                                                        Heap Fetches: 7
                                                        Buffers: shared hit=26
                                            ->  Hash (cost=1.78..1.78 rows=78 width=29) (actual time=0.029..0.029 rows=78 loops=1)
                                                  Buckets: 1024  Batches: 1  Memory Usage: 13kB
                                                  Buffers: shared hit=1
                                                  ->  Seq Scan on "Products" p_1 (cost=0.00..1.78 rows=78 width=29) (actual time=0.003..0.011 rows=78 loops=1)
                                                        Buffers: shared hit=1
                                      ->  Hash (cost=1.09..1.09 rows=9 width=52) (actual time=0.006..0.006 rows=9 loops=1)
                                            Buckets: 1024  Batches: 1  Memory Usage: 9kB
                                            Buffers: shared hit=1
                                            ->  Seq Scan on "Categories" c_1 (cost=0.00..1.09 rows=9 width=52) (actual time=0.002..0.003 rows=9 loops=1)
                                                  Buffers: shared hit=1

Planning:
  Buffers: shared hit=34
Planning Time: 0.954 ms
Execution Time: 0.608 ms
```

### 2

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT DISTINCT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Production"."Categories" c
JOIN "Production"."Products" p ON c.categoryid = p.categoryid
JOIN "Sales"."OrderDetails" od ON p.productid = od.productid
JOIN "Sales"."Orders" o ON od.orderid = o.orderid
WHERE o.custid = 1

EXCEPT

SELECT DISTINCT
    p.productname,
    p.unitprice,
    c.categoryname
FROM "Production"."Categories" c
JOIN "Production"."Products" p ON c.categoryid = p.categoryid
JOIN "Sales"."OrderDetails" od ON p.productid = od.productid
JOIN "Sales"."Orders" o ON od.orderid = o.orderid
WHERE o.custid IN (2, 3);
```
```sql
 SetOp Except  (cost=144.53..144.98 rows=16 width=178) (actual time=0.435..0.448 rows=10 loops=1)
   Buffers: shared hit=99
   ->  Sort  (cost=144.53..144.64 rows=45 width=178) (actual time=0.434..0.440 rows=34 loops=1)
         Sort Key: "*SELECT* 1".productname, "*SELECT* 1".unitprice, "*SELECT* 1".categoryname
         Sort Method: quicksort  Memory: 27kB
         Buffers: shared hit=99
         ->  Append  (cost=62.33..143.30 rows=45 width=178) (actual time=0.169..0.391 rows=34 loops=1)
               Buffers: shared hit=99
               ->  Subquery Scan on "*SELECT* 1"  (cost=62.33..62.65 rows=16 width=73) (actual time=0.169..0.177 rows=11 loops=1)
                     Buffers: shared hit=57
                     ->  Unique  (cost=62.33..62.49 rows=16 width=69) (actual time=0.167..0.173 rows=11 loops=1)
                           Buffers: shared hit=57
                           ->  Sort  (cost=62.33..62.37 rows=16 width=69) (actual time=0.166..0.169 rows=12 loops=1)
                                 Sort Key: p.productname, p.unitprice, c.categoryname
                                 Sort Method: quicksort  Memory: 25kB
                                 Buffers: shared hit=57
                                 ->  Hash Join  (cost=1.63..62.01 rows=16 width=69) (actual time=0.090..0.153 rows=12 loops=1)
                                       Hash Cond: (p.categoryid = c.categoryid)
                                       Buffers: shared hit=57
                                       ->  Nested Loop  (cost=0.42..60.74 rows=16 width=25) (actual time=0.073..0.133 rows=12 loops=1)
                                             Buffers: shared hit=56
                                             ->  Nested Loop  (cost=0.28..58.09 rows=16 width=4) (actual time=0.069..0.114 rows=12 loops=1)
                                                   Buffers: shared hit=32
                                                   ->  Seq Scan on "Orders" o  (cost=0.00..24.38 rows=6 width=4) (actual time=0.060..0.083 rows=6 loo
ps=1)
                                                         Filter: (custid = 1)
                                                         Rows Removed by Filter: 824
                                                         Buffers: shared hit=14
                                                   ->  Index Only Scan using pk_od on "OrderDetails" od  (cost=0.28..5.59 rows=3 width=8) (actual time=0.004..0.004 rows=2 loops=6)
                                                         Index Cond: (orderid = o.orderid)
                                                         Heap Fetches: 9
                                                         Buffers: shared hit=18
                                             ->  Index Scan using "PK_Products" on "Products" p  (cost=0.14..0.17 rows=1 width=29) (actual time=0.001..0.001 rows=1 loops=12)
                                                   Index Cond: (productid = od.productid)
                                                   Buffers: shared hit=24
                                       ->  Hash  (cost=1.09..1.09 rows=9 width=52) (actual time=0.009..0.010 rows=9 loops=1)
                                             Buckets: 1024  Batches: 1  Memory Usage: 9kB
                                             Buffers: shared hit=1
                                             ->  Seq Scan on "Categories" c  (cost=0.00..1.09 rows=9 width=52) (actual time=0.004..0.005 rows=9 loops=1)
                                                   Buffers: shared hit=1
               ->  Subquery Scan on "*SELECT* 2"  (cost=79.84..80.42 rows=29 width=73) (actual time=0.199..0.210 rows=23 loops=1)
                     Buffers: shared hit=42
                     ->  Unique  (cost=79.84..80.13 rows=29 width=69) (actual time=0.199..0.207 rows=23 loops=1)
                           Buffers: shared hit=42
                           ->  Sort  (cost=79.84..79.91 rows=29 width=69) (actual time=0.198..0.201 rows=27 loops=1)
                                 Sort Key: p_1.productname, p_1.unitprice, c_1.categoryname
                                 Sort Method: quicksort  Memory: 26kB
                                 Buffers: shared hit=42
                                 ->  Hash Join  (cost=4.24..79.14 rows=29 width=69) (actual time=0.092..0.184 rows=27 loops=1)
                                       Hash Cond: (p_1.categoryid = c_1.categoryid)
                                       Buffers: shared hit=42
                                       ->  Hash Join  (cost=3.04..77.83 rows=29 width=25) (actual time=0.083..0.169 rows=27 loops=1)
                                             Hash Cond: (od_1.productid = p_1.productid)
                                             Buffers: shared hit=41
                                             ->  Nested Loop  (cost=0.28..74.99 rows=29 width=4) (actual time=0.042..0.121 rows=27 loops=1)
                                                   Buffers: shared hit=40
                                                   ->  Seq Scan on "Orders" o_1  (cost=0.00..24.38 rows=11 width=4) (actual time=0.038..0.092 rows=11 loops=1)
                                                         Filter: (custid = ANY ('{2,3}'::integer[]))
                                                         Rows Removed by Filter: 819
                                                         Buffers: shared hit=14
                                                   ->  Index Only Scan using pk_od on "OrderDetails" od_1  (cost=0.28..4.57 rows=3 width=8) (actual time=0.002..0.002 rows=2 loops=11)
                                                         Index Cond: (orderid = o_1.orderid)
                                                         Heap Fetches: 7
                                                         Buffers: shared hit=26
                                             ->  Hash  (cost=1.78..1.78 rows=78 width=29) (actual time=0.036..0.036 rows=78 loops=1)
                                                   Buckets: 1024  Batches: 1  Memory Usage: 13kB
                                                   Buffers: shared hit=1
                                                   ->  Seq Scan on "Products" p_1  (cost=0.00..1.78 rows=78 width=29) (actual time=0.004..0.017 rows=78 loops=1)
                                                         Buffers: shared hit=1
                                       ->  Hash  (cost=1.09..1.09 rows=9 width=52) (actual time=0.006..0.006 rows=9 loops=1)
                                             Buckets: 1024  Batches: 1  Memory Usage: 9kB
                                             Buffers: shared hit=1
                                             ->  Seq Scan on "Categories" c_1  (cost=0.00..1.09 rows=9 width=52) (actual time=0.001..0.003 rows=9 loops=1)
                                                   Buffers: shared hit=1
 Planning:
   Buffers: shared hit=34
 Planning Time: 0.835 ms
 Execution Time: 0.530 ms
(77 rows)
 ```

Одинаковы: 
 * Структура плана: оба используют SetOp Except → Sort → Append → два подзапроса
 * Операции и последовательность: те же join methods, scan types, сортировки
 * Количество обработанных строк: 34 строки в итоге, 10 строк после EXCEPT
 * Используемые индексы: PK_Products, pk_od
 * Buffers: shared hit=99

Отличается только времея исполнения:
Execution Time: 0.564 ms / 0.530 ms 
Planning Time: 0.988 ms / 0.835 ms

### 3
Нет, порядок таблиц в предложении FROM напрямую не влияет на производительность запроса. Оптимизатор достаточно умён, чтобы самому выбрать оптимальный порядок соединений.

### 4

#### Создадим данные
```sql
CREATE TABLE large_orders AS 
SELECT 
    generate_series(1, 100000) as order_id,
    (random()*1000)::int as customer_id,
    'product_' || (random()*100)::int as product_name;

CREATE TABLE small_customers AS
SELECT 
    generate_series(1, 100) as customer_id,
    'customer_' || generate_series(1, 100) as customer_name;

CREATE INDEX idx_large_orders_customer_id ON large_orders(customer_id);
CREATE INDEX idx_small_customers_id ON small_customers(customer_id);

ANALYZE large_orders, small_customers;
```

#### Большая таблица слева
```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT COUNT(*)
FROM large_orders lo
JOIN small_customers sc ON lo.customer_id = sc.customer_id;
```

```sql
                                                                                QUERY PLAN                                                                                 
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=357.34..357.35 rows=1 width=8) (actual time=5.405..5.412 rows=1 loops=1)
   Buffers: shared hit=5 read=8
   ->  Merge Join  (cost=2.43..332.37 rows=9990 width=0) (actual time=0.054..4.021 rows=10106 loops=1)
         Merge Cond: (sc.customer_id = lo.customer_id)
         Buffers: shared hit=5 read=8
         ->  Index Only Scan using idx_small_customers_id on small_customers sc  (cost=0.14..13.64 rows=100 width=4) (actual time=0.017..0.071 rows=100 loops=1)
               Heap Fetches: 100
               Buffers: shared hit=2
         ->  Index Only Scan using idx_large_orders_customer_id on large_orders lo  (cost=0.29..1868.29 rows=100000 width=4) (actual time=0.016..2.009 rows=10159 loops=1)
               Heap Fetches: 0
               Buffers: shared hit=3 read=8
 Planning:
   Buffers: shared hit=69 read=6
 Planning Time: 2.007 ms
 Execution Time: 6.043 ms
(15 rows)
```

Однако при втором запуске уже меньшее время планирования:
```sql

                                                                                QUERY PLAN                                                                                 
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=357.34..357.35 rows=1 width=8) (actual time=4.836..4.838 rows=1 loops=1)
   Buffers: shared hit=13
   ->  Merge Join  (cost=2.43..332.37 rows=9990 width=0) (actual time=0.052..3.779 rows=10106 loops=1)
         Merge Cond: (sc.customer_id = lo.customer_id)
         Buffers: shared hit=13
         ->  Index Only Scan using idx_small_customers_id on small_customers sc  (cost=0.14..13.64 rows=100 width=4) (actual time=0.017..0.320 rows=100 loops=1)
               Heap Fetches: 100
               Buffers: shared hit=2
         ->  Index Only Scan using idx_large_orders_customer_id on large_orders lo  (cost=0.29..1868.29 rows=100000 width=4) (actual time=0.014..1.532 rows=10159 loops=1)
               Heap Fetches: 0
               Buffers: shared hit=11
 Planning:
   Buffers: shared hit=7
 Planning Time: 0.625 ms
 Execution Time: 4.945 ms
(15 rows)
```


#### Большая таблица справа
```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)  
SELECT COUNT(*)
FROM small_customers sc
JOIN large_orders lo ON sc.customer_id = lo.customer_id;
```

```sql

                                                                                QUERY PLAN                                                                                 
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
 Aggregate  (cost=357.34..357.35 rows=1 width=8) (actual time=6.259..6.261 rows=1 loops=1)
   Buffers: shared hit=13
   ->  Merge Join  (cost=2.43..332.37 rows=9990 width=0) (actual time=0.054..4.880 rows=10106 loops=1)
         Merge Cond: (sc.customer_id = lo.customer_id)
         Buffers: shared hit=13
         ->  Index Only Scan using idx_small_customers_id on small_customers sc  (cost=0.14..13.64 rows=100 width=4) (actual time=0.010..0.058 rows=100 loops=1)
               Heap Fetches: 100
               Buffers: shared hit=2
         ->  Index Only Scan using idx_large_orders_customer_id on large_orders lo  (cost=0.29..1868.29 rows=100000 width=4) (actual time=0.019..2.092 rows=10159 loops=1)
               Heap Fetches: 0
               Buffers: shared hit=11
 Planning:
   Buffers: shared hit=7
 Planning Time: 0.470 ms
 Execution Time: 6.377 ms
(15 rows)
```

Вывод: оптимизатор умный (я бы так не смог, он очень крутой)