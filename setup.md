C:\Users\SCE>;docker exec -it pg18 psql -U postgres
psql (18.7 (Debian 18.7-1.pgdg13+5))
Type "help" for help.

postgres=# \c demo_shop
You are now connected to database "demo_shop" as user "postgres".
demo_shop=# -- 1. 顧客主表
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    national_id VARCHAR(20) UNIQUE NOT NULL, -- 候選鍵
    email VARCHAR(100) UNIQUE NOT NULL,      -- 候選鍵
    full_name VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 2. 顧客進階檔案 (1對1 關聯示範：PK 同時是 FK)
CREATE TABLE customer_profiles (
    customer_id INT PRIMARY KEY,
    address VARCHAR(200),
    birth_date DATE,
    member_level VARCHAR(20) DEFAULT '一般會員',
    CONSTRAINT fk_profile_customer
        FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
        ON DELETE CASCADE -- 若刪除顧客，檔案一併刪除
);

-- 3. 商品表
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    sku VARCHAR(30) UNIQUE NOT NULL,         -- 候選鍵 (商品貨號)
    product_name VARCHAR(100) NOT NULL,
    current_price NUMERIC(10, 2) NOT NULL CHECK (current_price >= 0),
    stock_quantity INT NOT NULL CHECK (stock_quantity >= 0)
);

-- 4. 訂單主表 (1對多 關聯示範)
(3, 1, 1, 790.00);  -- 訂單3 買了 1個 無線滑鼠輸線ntity, unit_price) VALUESUES VALUES史訂單金額）
ERROR:  relation "customers" already exists
ERROR:  relation "customer_profiles" already exists
ERROR:  relation "products" already exists
ERROR:  relation "orders" already exists
ERROR:  relation "order_items" already exists
INSERT 0 3
INSERT 0 2
INSERT 0 4
INSERT 0 3
INSERT 0 4
demo_shop=# SELECT * FROM customers;
SELECT * FROM customer_profiles;
SELECT * FROM products;
SELECT * FROM orders;
SELECT * FROM order_items;
 customer_id | national_id |      email       | full_name |         created_at
-------------+-------------+------------------+-----------+----------------------------
           1 | A123456789  | ming@example.com | 王小明    | 2026-12-18 07:08:49.721208
           2 | B234567890  | hua@example.com  | 李小華    | 2026-12-18 07:08:49.721208
           3 | C345678901  | shan@example.com | 張大山    | 2026-12-18 07:08:49.721208
(3 rows)

 customer_id |         address         | birth_date | member_level
-------------+-------------------------+------------+--------------
           1 | 台北市信義區市府路1號   | 1992-05-20 | VIP
           2 | 高雄市前鎮區中山二路2號 | 1995-11-11 | 黃金會員
(2 rows)

 product_id |    sku    | product_name | current_price | stock_quantity
------------+-----------+--------------+---------------+----------------
          1 | MOUSE-001 | 無線滑鼠     |        790.00 |             30
          2 | KEYB-001  | 機械鍵盤     |       2490.00 |             20
          3 | CABLE-001 | USB-C 傳輸線 |        290.00 |             50
          4 | LAMP-001  | 螢幕掛燈     |       1290.00 |             15
(4 rows)

 order_id | customer_id |         order_date         |  status
----------+-------------+----------------------------+-----------
        1 |           1 | 2026-12-18 07:08:49.743548 | completed
        2 |           1 | 2026-12-18 07:08:49.743548 | pending
        3 |           2 | 2026-12-18 07:08:49.743548 | completed
(3 rows)

 order_id | product_id | quantity | unit_price
----------+------------+----------+------------
        1 |          1 |        1 |     790.00
        1 |          3 |        2 |     290.00
        2 |          2 |        1 |    2490.00
        3 |          1 |        1 |     790.00
(4 rows) 幫我寫成一個前置作業的文檔 我想要帶回家看
