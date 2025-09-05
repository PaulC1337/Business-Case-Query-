# Business Case Query

A collection of SQL business case queries designed to solve real-world data problems.  
Each query includes a clear **problem statement**, the **SQL solution**, and an explanation.  

---

## Example Problem

**Question:**  
Find the number of products heavier than 5 ounces for each store on June 3, 2019.  
Return the store name, the update date, and the number of qualifying products (`name_cnt`).  
Only include stores with fewer than 20 such products.  

**SQL Solution:**  
```sql
SELECT 
    name_store,
    date_upd::DATE AS upd_date,
    COUNT(*) AS name_cnt
FROM products_data
WHERE date_upd::DATE = '2019-06-03'
  AND units = 'oz'
  AND weight > 5
GROUP BY name_store, date_upd::DATE
HAVING COUNT(*) < 20;
```

**Business Value:**

This helps operations teams identify which stores lack heavier-sized products so they can rebalance inventory, improve sales opportunities, and ensure consistent customer experience across locations.
