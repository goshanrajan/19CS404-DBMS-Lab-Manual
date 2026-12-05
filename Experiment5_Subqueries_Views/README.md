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
-- Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose Address as Delhi and age below 30

Sample table: CUSTOMERS

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------

1          Ramesh     32              Ahmedabad     2000
2          Khilan        25              Delhi                 1500
3          Kaushik      23              Kota                  2000
4          Chaitali       25             Mumbai            6500
5          Hardik        27              Bhopal              8500
6          Komal         22              Hyderabad       4500

7           Muffy          24              Indore            10000

 
 

For example:

Result
ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
2           Khilan      25          Delhi       1500


```sql
1

2

4

SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi' AND AGE < 30
ORDER BY ID ASC;
```

**Output:**
<img width="1275" height="370" alt="image" src="https://github.com/user-attachments/assets/c7aab80a-2189-4acc-88de-e24b80c62fcc" />



**Question 2**
---
-- From the following tables write a SQL query to find salespeople who had more than one customer. Return salesman_id and name.
salesman table

type

numeric(5)
varchar(30)
varchar(15)
decimal(5,2)

name

salesman_id
name
city
commission

customer table

type

customer_id int
text
text
int
salesman_id int

For example:

Result

salesman_id

name

cust_name
city
grade

name

5001
5002

James Hoog
Nail Knite

```sql
-- SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c
ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(c.customer_id) > 1
ORDER BY s.salesman_id;
```

**Output:**

<img width="1277" height="412" alt="image" src="https://github.com/user-attachments/assets/ebbbb661-4c84-424e-a593-74ec0cd185b9" />


**Question 3**
---
-- Write a query to display all the customers whose ID is the difference between the salesperson ID of Mc Lyon and 2001.

salesman table

type

numeric(5)
varchar(30)
varchar(15)
decimal(5,2)

name

salesman_id
name
city
commission

customer table

type

name

customer_id

cust_name

city
grade
salesman_id

int
text

text
int
int

```sql
-- SELECT *
FROM customer
WHERE customer_id = (
    SELECT salesman_id - 2001
    FROM salesman
    WHERE name = 'Mc Lyon'
);
```

**Output:**

<img width="1271" height="345" alt="image" src="https://github.com/user-attachments/assets/5f0e3269-8aa8-4f6b-b8a8-12e58caf5a90" />


**Question 4**
---
-- Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose AGE is LESS than $30

Sample table: CUSTOMERS

<img width="810" height="662" alt="image" src="https://github.com/user-attachments/assets/9f945e46-6704-475f-a608-2cea66525ac4" />


```sql
-- SELECT *
FROM CUSTOMERS
WHERE AGE < 30
ORDER BY ID ASC;
```

**Output:**
<img width="1250" height="527" alt="image" src="https://github.com/user-attachments/assets/54ad2520-4d18-470e-b3f8-f6867e869266" />


**Question 5**
---
--Write a SQL query to Retrieve the names of customers who have a phone number that is not shared with any other customer.

SAMPLE TABLE: customer

name             type
---------------  ---------------
id               INTEGER
name             TEXT
city             TEXT
email            TEXT
phone            INTEGER
For example:

Result
name
---------------
Aarti Desai
Vivek Sharma
Nisha Patel
Rajesh Singh
Radha Iyer


```sql
--SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(*) = 1
);
```

**Output:**
<img width="1276" height="472" alt="image" src="https://github.com/user-attachments/assets/93eaaff5-c057-46c9-8197-fe37e318bfa4" />


**Question 6**
---
-- Write a SQL query to retrieve all columns from the CUSTOMERS table for customers whose salary is greater than $4500.

Sample table: CUSTOMERS

ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------

1          Ramesh     32              Ahmedabad     2000
2          Khilan        25              Delhi                 1500
3          Kaushik      23              Kota                  2000
4          Chaitali       25             Mumbai            6500
5          Hardik        27              Bhopal              8500
6          Komal         22              Hyderabad       4500

7           Muffy          24              Indore            10000

 
 

For example:

Result
ID          NAME        AGE         ADDRESS     SALARY
----------  ----------  ----------  ----------  ----------
4           Chaitali    25          Mumbai      6500
5           Hardik      27          Bhopal      8500
7           Muffy       24          Indore      10000

```sql
-- SELECT *
FROM CUSTOMERS
WHERE SALARY > 4500
ORDER BY ID ASC;
```

**Output:**
<img width="1271" height="441" alt="image" src="https://github.com/user-attachments/assets/1255442f-2270-498d-af00-a489337421a4" />


**Question 7**
---
-- Write a SQL query that retrieves the names of students and their corresponding grades, where the grade is equal to the minimum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)
<img width="602" height="233" alt="image" src="https://github.com/user-attachments/assets/5c1a9b63-673f-4797-b080-54b57bbd85a4" />



For example:

Result
student_name     grade
---------------  ---------------
Bob              85
Frank            85
John             85

```sql
-- SELECT student_name, grade
FROM GRADES g
WHERE grade = (
    SELECT MIN(grade)
    FROM GRADES
    WHERE subject = g.subject
)
ORDER BY grade ASC, student_name ASC;
```

**Output:**

<img width="1287" height="435" alt="image" src="https://github.com/user-attachments/assets/09991f75-3eeb-423f-90f3-9f5120a0d599" />


**Question 8**
---
-- Write a SQL query to List departments with names longer than the average length

Departments Table (attributes: department_id, department_name)
<img width="866" height="134" alt="image" src="https://github.com/user-attachments/assets/0f0215ac-b550-4b57-94b8-d33c9c4122f1" />



For example:

Result
depar  department_name
-----  ---------------
5      Anesthesiologis


```sql
-- SELECT department_id, department_name
FROM Departments
WHERE LENGTH(department_name) > (
    SELECT AVG(LENGTH(department_name))
    FROM Departments
);
```

**Output:**

<img width="1287" height="410" alt="image" src="https://github.com/user-attachments/assets/ff8c005c-becd-44cb-b96d-b354b9bc2502" />

**Question 9**
---
-- Write a SQL query that retrieves the all the columns from the Table Grades, where the grade is equal to the minimum grade achieved in each subject.

Sample table: GRADES (attributes: student_id, student_name, subject, grade)
<img width="602" height="233" alt="image" src="https://github.com/user-attachments/assets/6488bc95-e79b-4f5b-afbf-09a30271f2cd" />



For example:

Result
student_id       student_name     subject          grade
---------------  ---------------  ---------------  ---------------
2                Bob              Math             85
6                Frank            Science          85
7                John             Social           85

```sql
-- SELECT *
FROM GRADES
WHERE grade = (
    SELECT MIN(grade)
    FROM GRADES AS G2
    WHERE G2.subject = GRADES.subject
);
```

**Output:**
<img width="1272" height="462" alt="image" src="https://github.com/user-attachments/assets/ab2e1430-2bae-44bd-9d91-d76b46da7d7a" />


**Question 10**
---
-- Write a SQL query to Find employees who have an age less than the average age of employees with incomes over 1 million

Employee Table

name             type

------------   ---------------

id                    INTEGER

name              TEXT

age                 INTEGER

city                 TEXT

income           INTEGER

For example:

Result
id     name             age              city             income
-----  ---------------  ---------------  ---------------  ----------
101    Peter            32               NewYork          200000
102    Mark             32               California       300000
103    Donald           25               Arizona          1000000
105    Linklon          32               Georgia          250000


```sql
-- SELECT
    id,
    name,
    age,
    city,
    income
FROM Employee
WHERE age IS NOT NULL
  AND age < (
      SELECT AVG(CAST(age AS REAL))
      FROM Employee
      WHERE income > 1000000
        AND age IS NOT NULL
  );
```

**Output:**

<img width="1272" height="437" alt="image" src="https://github.com/user-attachments/assets/9cadad79-e3b9-43d4-87ff-1ede602330f3" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
