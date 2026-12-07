# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--

<img width="1435" height="852" alt="image" src="https://github.com/user-attachments/assets/efd18ca7-7a48-40d7-a8da-59cc26f21e97" />


```sql
select o.ord_no , o.purch_amt , o.ord_date , c.cust_name ,c.city as "customer_city" , c.grade , s.name as salesman_name , s.city as salesman_city , s.commission
from orders o
join customer c 
  on c.salesman_id = o.salesman_id
  and c.customer_id = o.customer_id
join salesman s
  on s.salesman_id = o.salesman_id;
```

**Output:**
<img width="1386" height="758" alt="image" src="https://github.com/user-attachments/assets/55eeb75a-006a-4bf0-80bf-c5da28626a0e" />


**Question 2**
---
<img width="1383" height="915" alt="image" src="https://github.com/user-attachments/assets/94c5b779-e328-43aa-a36a-6bc0ffcbc125" />

```sql
select p.* , d.first_name as doctor_name
from patients p
inner join doctors d
  on d.doctor_id = p.doctor_id;
```

**Output:**

<img width="1385" height="622" alt="image" src="https://github.com/user-attachments/assets/6d8f74e3-d57b-4d83-988f-0ec85f70c078" />


**Question 3**
---
<img width="1396" height="836" alt="image" src="https://github.com/user-attachments/assets/b4767ab4-c88e-47dd-b9ec-654ee937bc48" />


```sql

select c.cust_name , c.city , o.ord_no , o.ord_date , o.purch_amt as "Order Amount"
from customer c
left join orders o
    on c.customer_id = o.customer_id
order by o.ord_date ASC
```

**Output:**
<img width="1387" height="907" alt="image" src="https://github.com/user-attachments/assets/dabfade3-e7d0-4cd9-803f-444bfbbf6b6b" />


**Question 4**
---

<img width="1433" height="437" alt="image" src="https://github.com/user-attachments/assets/ec91745a-9ea3-459e-9e57-64a4e9ce97c8" />


```sql
select s.name 
from salesman s
left join customer c
 on c.salesman_id = s.salesman_id
where c.city = 'New York'

```

**Output:**

<img width="552" height="417" alt="image" src="https://github.com/user-attachments/assets/43d38f2a-2dbd-4cfc-9db5-3d93e31977b2" />


**Question 5**
---
<img width="1422" height="822" alt="image" src="https://github.com/user-attachments/assets/050cfa3d-3881-4912-8107-6f2a6c5c830a" />

```sql
select n.nurse_id , d.department_name 
from nurses n
inner join departments d
 on d.department_id = n.department_id
where n.first_name = 'David' AND n.last_name = 'Moore';

```

**Output:**

<img width="1302" height="416" alt="image" src="https://github.com/user-attachments/assets/80197dd2-31cb-49ec-b03f-cf13cd878fff" />


**Question 6**
---
-- Paste Question 6 here

```sql
-- Paste your SQL code below for Question 6
```

**Output:**

![Output6](output.png)

**Question 7**
---

<img width="1432" height="450" alt="image" src="https://github.com/user-attachments/assets/d74259e7-bf37-4df3-9344-08f086af1fa5" />

```sql
select c.*
from customer c
left join salesman s
  on s.salesman_id = c.salesman_id
where s.name = 'Mc Lyon';
```

**Output:**
<img width="1441" height="873" alt="image" src="https://github.com/user-attachments/assets/b330e99f-f4ef-42a3-9bc2-991989947a6b" />


**Question 8**
---
<img width="871" height="437" alt="image" src="https://github.com/user-attachments/assets/2562a41c-1187-4bf3-8228-fc0f81841b41" />


```sql

select c.cust_name , c.city , o.ord_no , o.ord_date , o.purch_amt as "Order Amount" , s.name , s.commission
from customer c
left join orders o
  on c.salesman_id = o.salesman_id
  and c.customer_id = o.customer_id
left join salesman s
  on s.salesman_id = c.salesman_id
```

**Output:**

<img width="1241" height="767" alt="image" src="https://github.com/user-attachments/assets/719bd1ef-bf7b-4768-8307-82652b2b0fa5" />

**Question 9**
---
<img width="1242" height="831" alt="image" src="https://github.com/user-attachments/assets/75f39ca6-ed79-4c28-be5d-a83469d13f63" />

```sql
select o.ord_no , o.ord_date , o.purch_amt , c.cust_name as "Customer Name" , c.grade , s.name as "Salesman" , s.commission
from orders o
left join customer c
  on c.salesman_id = o.salesman_id
  and c.customer_id = o.customer_id
left join salesman s
  on s.salesman_id = o.salesman_id
```

**Output:**

<img width="1247" height="752" alt="image" src="https://github.com/user-attachments/assets/19e838de-b8e9-4be5-9d21-c2d74515b952" />


**Question 10**
---
<img width="1207" height="631" alt="image" src="https://github.com/user-attachments/assets/9b57fbfd-b67d-4a48-994c-8001318bbd17" />

```sql
select c.cust_name AS "Customer Name" , c.city , s.name AS "Salesman" , s.commission
from customer c
left join salesman s
  on s.salesman_id = c.salesman_id
where s.commission > 0.12;
```

**Output:**

<img width="1242" height="786" alt="image" src="https://github.com/user-attachments/assets/8436bd76-eb21-42f1-86b0-41d1374508f6" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
