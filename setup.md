這是一份為你量身打造的**「帶回家複習版」前置作業與資料庫建置文檔**。你可以直接將以下內容複製並存成一個 `.md` (Markdown) 檔案，或者存成筆記，隨時在自己的電腦（或 Docker 環境）中重建出跟你剛剛在課堂上一模一樣的完整練習環境！

---

# 📦 PostgreSQL 電商資料庫 (`demo_shop`) 快速建置手冊

本文件記錄了完整的資料庫初始化流程、表格結構設計，以及用來練習 JOIN 的初始測試資料。

---

## 🛠️ 第一步：透過 Docker 啟動並進入 PostgreSQL

如果你在家裡也有安裝 Docker，可以透過以下終端機指令快速啟動一個 PostgreSQL 容器並連線：

```bash
# 1. 啟動名為 pg18 的 PostgreSQL 容器 (若容器已存在可略過此步)
docker run --name pg18 -e POSTGRES_PASSWORD=postgres -d -p 5432:5432 postgres:latest

# 2. 進入容器內的 psql 命令介面
docker exec -it pg18 psql -U postgres
```

---

## 🏗️ 第二步：建立並切換資料庫

在 `psql` 提示字元中，執行以下指令建立你的練習資料庫並切換過去：

```sql
-- 建立資料庫
CREATE DATABASE demo_shop;

-- 切換到 demo_shop 資料庫 (PostgreSQL 專用指令)
\c demo_shop
```

---

## 📊 第三步：建立表格結構 (Schema Design)

請一次性複製貼上以下 SQL 語法，建立 5 張互相有關聯的資料表：

```sql
-- 1. 顧客主表
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    national_id VARCHAR(20) UNIQUE NOT NULL, -- 候選鍵 (身分證字號)
    email VARCHAR(100) UNIQUE NOT NULL,      -- 候選鍵 (電子信箱)
    full_name VARCHAR(50) NOT NULL,          -- 顧客姓名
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
        ON DELETE CASCADE -- 若刪除顧客，對應的進階檔案一併刪除
);

-- 3. 商品表
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    sku VARCHAR(30) UNIQUE NOT NULL,         -- 候選鍵 (商品貨號)
    product_name VARCHAR(100) NOT NULL,      -- 商品名稱
    current_price NUMERIC(10, 2) NOT NULL CHECK (current_price >= 0), -- 單價
    stock_quantity INT NOT NULL CHECK (stock_quantity >= 0)          -- 庫存量
);

-- 4. 訂單主表 (1對多 關聯示範)
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT NOT NULL,                -- 哪位顧客買的
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'pending',    -- 訂單狀態 (completed/pending等)
    CONSTRAINT fk_order_customer
        FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- 5. 訂單明細表 (多對多 關聯的拆解表)
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT NOT NULL CHECK (quantity > 0),         -- 購買數量
    unit_price NUMERIC(10, 2) NOT NULL CHECK (unit_price >= 0), -- 購買當下的單價
    PRIMARY KEY (order_id, product_id),                 -- 複合主鍵
    CONSTRAINT fk_item_order
        FOREIGN KEY (order_id) REFERENCES orders(order_id) ON DELETE CASCADE,
    CONSTRAINT fk_item_product
        FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

---

## 📥 第四步：注入測試資料 (Seed Data)

執行以下指令，寫入示範用的測試資料，包含顧客、個人檔案、商品、訂單與明細：

```sql
-- 1. 寫入顧客資料
INSERT INTO customers (national_id, email, full_name) VALUES 
('A123456789', 'ming@example.com', '王小明'),
('B234567890', 'hua@example.com', '李小華'),
('C345678901', 'shan@example.com', '張大山');

-- 2. 寫入顧客進階檔案 (1對1)
INSERT INTO customer_profiles (customer_id, address, birth_date, member_level) VALUES 
(1, '台北市信義區市府路1號', '1992-05-20', 'VIP'),
(2, '高雄市前鎮區中山二路2號', '1995-11-11', '黃金會員');
-- 註：編號 3 的張大山故意不建立 profile，用來練習 LEFT JOIN

-- 3. 寫入商品資料
INSERT INTO products (sku, product_name, current_price, stock_quantity) VALUES 
('MOUSE-001', '無線滑鼠', 790.00, 30),
('KEYB-001', '機械鍵盤', 2490.00, 20),
('CABLE-001', 'USB-C 傳輸線', 290.00, 50),
('LAMP-001', '螢幕掛燈', 1290.00, 15);
-- 註：螢幕掛燈故意不放入訂單，用來練習 LEFT JOIN 找滯銷品

-- 4. 寫入訂單主表
INSERT INTO orders (customer_id, status) VALUES 
(1, 'completed'),  -- 訂單 1 (王小明)
(1, 'pending'),    -- 訂單 2 (王小明)
(2, 'completed');  -- 訂單 3 (李小華)

-- 5. 寫入訂單明細
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES 
(1, 1, 1, 790.00),  -- 訂單 1 買了 1個 無線滑鼠
(1, 3, 2, 290.00),  -- 訂單 1 買了 2條 USB-C 傳輸線
(2, 2, 1, 2490.00), -- 訂單 2 買了 1個 機械鍵盤
(3, 1, 1, 790.00);  -- 訂單 3 買了 1個 無線滑鼠
```

---

## 🔍 第五步：驗證環境是否成功

你可以一次檢視所有表格的資料確認是否完整：

```sql
SELECT * FROM customers;
SELECT * FROM customer_profiles;
SELECT * FROM products;
SELECT * FROM orders;
SELECT * FROM order_items;
```

這樣就大功告成了！你可以隨時拿這份文檔回家，在自己的電腦上練習各種 `JOIN`、`GROUP BY` 與子查詢。
