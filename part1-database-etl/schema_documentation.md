# FlexiMart Database Schema Documentation

---

## 1. ENTITY: customers

**Purpose:**  
Stores registered customer information used for order processing and analytics.

**Attributes:**
- `customer_id` (PK): Unique customer identifier from source system  
- `first_name`: Customer first name  
- `last_name`: Customer last name  
- `email`: Customer email address (nullable)  
- `phone`: Contact phone number in standardized format  
- `city`: Customer city  
- `registration_date`: Date the customer registered  

**Relationships:**
- One customer can place many orders (1:M relationship with `orders`)

---

## 2. ENTITY: products

**Purpose:**  
Stores product catalog information.

**Attributes:**
- `product_id` (PK): Unique product identifier from source system  
- `product_name`: Name of the product  
- `category`: Standardized product category  
- `price`: Selling price of the product  
- `stock_quantity`: Available inventory count  

**Relationships:**
- One product can appear in many order_items records (1:M)

---

## 3. ENTITY: orders

**Purpose:**  
Stores customer order-level transaction data.

**Attributes:**
- `order_id` (PK): Auto-incremented order identifier  
- `customer_id` (FK): References `customers.customer_id`  
- `order_date`: Date of order  
- `total_amount`: Total order value  
- `status`: Order processing status (Completed, Pending, Cancelled)  

**Relationships:**
- Each order belongs to one customer  
- One order can contain many order_items

---

## 4. ENTITY: order_items

**Purpose:**  
Stores line-level product details for each order.

**Attributes:**
- `order_item_id` (PK): Auto-incremented line item identifier  
- `order_id` (FK): References `orders.order_id`  
- `product_id` (FK): References `products.product_id`  
- `quantity`: Units purchased  
- `unit_price`: Price per unit at time of purchase  

---

## 5. Normalization Explanation (Third Normal Form)

The FlexiMart database schema is designed in Third Normal Form (3NF) to ensure data consistency, eliminate redundancy, and maintain data integrity.

Each table has a clearly defined primary key, and all non-key attributes are fully functionally dependent on that primary key. No table contains partial dependencies because no composite primary keys are used. For example, in the customers table, attributes such as first_name, email, and city depend only on customer_id.

The schema avoids transitive dependencies by separating entities into logical tables. Customer details are stored only in customers, product information only in products, and transactional data in orders and order_items. The many-to-many relationship between orders and products is resolved using the order_items table.

This design prevents update anomalies by allowing data changes in one location, insert anomalies by allowing customers and products to exist independently of orders, and delete anomalies by ensuring that deleting an order does not remove customer or product information.

---

## 6. Sample Data Representation

### customers

| customer_id | first_name | last_name | email                  |
|------------|-----------|----------|------------------------|
| C001       | Rahul     | Sharma   | rahul.sharma@gmail.com |
| C002       | Priya     | Patel    | priya.patel@yahoo.com  |

---

### products

| product_id | product_name | category     | price |
|-----------|--------------|-------------|-------|
| P001      | Laptop       | Electronics | 55000 |
| P002      | Headphones   | Electronics | 2500  |

---

### orders

| order_id | customer_id | order_date | total_amount | status    |
|---------|-------------|------------|--------------|-----------|
| 1       | C001        | 2024-01-15 | 57500        | Completed |
| 2       | C002        | 2024-02-10 | 2500         | Completed |

---

### order_items

| order_item_id | order_id | product_id | quantity | unit_price |
|--------------|----------|------------|----------|------------|
| 1            | 1        | P001       | 1        | 55000      |
| 2            | 1        | P002       | 1        | 2500       |
