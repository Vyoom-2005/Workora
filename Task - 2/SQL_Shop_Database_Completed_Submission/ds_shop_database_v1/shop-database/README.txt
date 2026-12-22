Shop database for Workora Data Science Task 2

A made-up online shop that sells home and everyday products in eight Indian cities.
No row describes a real person or business.

Tables
  customers.csv    customer_id, city, signup_date, signup_channel
  products.csv     product_id, product_name, category, list_price
  orders.csv       order_id, customer_id, order_date, status (delivered, cancelled or returned)
  order_items.csv  order_id, product_id, quantity, unit_price

Notes
  - Amounts are in rupees. unit_price is the price actually paid, which is lower than
    list_price during the two sales (10 to 25 October 2025 and 20 to 26 January 2026).
  - Revenue of a line = quantity x unit_price. Decide whether cancelled and returned
    orders count as revenue, and say why.
  - Orders run from January 2025 to June 2026.
