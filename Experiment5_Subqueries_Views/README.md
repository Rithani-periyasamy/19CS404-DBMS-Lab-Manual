# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--


<img width="1017" height="645" alt="image" src="https://github.com/user-attachments/assets/af724fbc-3679-42d2-b3ef-90e5e40f471b" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**


<img width="1235" height="327" alt="image" src="https://github.com/user-attachments/assets/12abb1ad-66f3-427d-8dfc-b30392f8c74a" />


**Question 2**
---

<img width="1098" height="665" alt="image" src="https://github.com/user-attachments/assets/2abe93e0-f110-490a-9c0f-3936e5ec8268" />


```sql
SELECT *
FROM employee
WHERE age < (
    SELECT AVG(age)
    FROM employee
    WHERE income > 250000
);
```

**Output:**

<img width="1252" height="541" alt="image" src="https://github.com/user-attachments/assets/ba9b21d9-fa4e-4bce-a53a-9996b6045c8f" />

**Question 3**
---

<img width="1272" height="666" alt="image" src="https://github.com/user-attachments/assets/099bf6b7-1f94-49ce-bb17-08cbb4cd6998" />

```sql
SELECT student_name, grade
FROM GRADES
WHERE grade = (
    SELECT MAX(grade)
    FROM GRADES AS g2
    WHERE g2.subject = GRADES.subject
);
```

**Output:**

<img width="801" height="547" alt="image" src="https://github.com/user-attachments/assets/3f5591d5-28b3-4911-bb94-dc784c8c58dc" />


**Question 4**
---
<img width="896" height="502" alt="image" src="https://github.com/user-attachments/assets/12ee3375-3513-4c7a-9bce-1c231dafac79" />


```sql
SELECT *
FROM Medications
WHERE dosage = (
    SELECT MAX(dosage)
    FROM Medications
);
```

**Output:**
<img width="917" height="385" alt="image" src="https://github.com/user-attachments/assets/402a188c-ba7c-423f-9d7b-cf22dee23304" />


**Question 5**
---
<img width="987" height="675" alt="image" src="https://github.com/user-attachments/assets/e0bcac2b-782e-4070-963b-4797763fda82" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY > 4500;
```

**Output:**

<img width="1203" height="422" alt="image" src="https://github.com/user-attachments/assets/671a9345-450f-4702-93c8-3938c7a212ff" />


**Question 6**
---
<img width="1172" height="562" alt="image" src="https://github.com/user-attachments/assets/dd84d11e-9bba-4b9e-9b98-7bed34ae4640" />


```sql
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(*) = 1
);
```

**Output:**

<img width="475" height="457" alt="image" src="https://github.com/user-attachments/assets/6e1f437c-2887-4d82-96c7-2392374fc1d6" />


**Question 7**
---

<img width="1027" height="497" alt="image" src="https://github.com/user-attachments/assets/158da28e-969b-4e17-bf84-b48321face65" />


```sql
SELECT department_id, department_name
FROM Departments
WHERE LENGTH(department_name) > (
    SELECT AVG(LENGTH(department_name))
    FROM Departments
);
```

**Output:**
<img width="676" height="402" alt="image" src="https://github.com/user-attachments/assets/d7280a1e-6ad6-4e5e-bf42-9350449d49dd" />


**Question 8**
---
<img width="1222" height="801" alt="image" src="https://github.com/user-attachments/assets/c807ad8b-51bf-4c42-8445-340b605ab089" />


```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM ORDERS
WHERE salesman_id IN (
    SELECT salesman_id
    FROM SALESMAN
    WHERE city = 'New York'
);
```

**Output:**
<img width="1212" height="457" alt="image" src="https://github.com/user-attachments/assets/317ee62c-f7b4-43f7-a326-c8001cc494a6" />


**Question 9**
---
<img width="1082" height="637" alt="image" src="https://github.com/user-attachments/assets/d4c2424f-5b2d-4532-8a68-974f3691a461" />


```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi' AND AGE < 30
ORDER BY ID;
```

**Output:**

<img width="1242" height="362" alt="image" src="https://github.com/user-attachments/assets/d01b7b9b-ab8e-4559-bf11-06ce2e577cdf" />


**Question 10**
---
<img width="1175" height="717" alt="image" src="https://github.com/user-attachments/assets/3ba321ac-cef6-4928-8e9d-2a39915b0d7a" />

```sql
SELECT salesman_id, name
FROM salesman
WHERE salesman_id IN (
    SELECT salesman_id
    FROM customer
    GROUP BY salesman_id
    HAVING COUNT(*) > 1
);
```

**Output:**
<img width="712" height="467" alt="image" src="https://github.com/user-attachments/assets/004f78d9-5d38-4424-ba0d-1fdfd53b9475" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
