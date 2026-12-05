# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
## Commom table 
```
CREATE TABLE Student (
    student_id NUMBER,
    student_name VARCHAR2(30),
    department VARCHAR2(20),
    marks NUMBER
);
```
## Output:
<img width="977" height="358" alt="image" src="https://github.com/user-attachments/assets/f1c3b018-b25d-43e7-aa49-ec4a26c44d80" />

**Question 1**
Write a SQL statement to change the EMAIL and COMMISSION_PCT column of the following EMPLOYEES table with 'not available' and 0.55 for those employees whose DEPARTMENT_ID is 110.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id
For example:

Test	Result
SELECT EMPLOYEE_ID,FIRST_NAME,EMAIL,COMMISSION_PCT FROM EMPLOYEES 
WHERE DEPARTMENT_ID=110 LIMIT 1;
EMPLOYEE_ID  FIRST_NAME  EMAIL          COMMISSION_PCT
-----------  ----------  -------------  --------------
205          Shelley     not available  0.55

```sql
update EMPLOYEES set email='not available' where department_id=110;
update EMPLOYEES set commission_pct=0.55 where department_id=110;
```
**Output:**

<img width="1227" height="382" alt="image" src="https://github.com/user-attachments/assets/bb1962b9-99a2-496f-a214-5ffdc547303d" />


**Question 2**
---
Write a SQL query to reduce the reorder level by 30% where cost price is more than 50 and quantity in stock is less than 100 in the products table.

Products Table 

name          type       
----------    ---------- 
product_id     INT PRIMARY KEY        
product_name   VARCHAR(10) 
category       VARCHAR(50) 
cost_price     DECIMAL(10) 
sell_price     DECIMAL(10) 
reorder_lvl    INT        
quantity       INT        
supplier_id    INT               
For example:

Test	Result
--pragma table_info('products');
select changes();
changes()
----------
2

```sql
update products set reorder_lvl=reorder_lvl *0.70 where cost_price>50 and quantity<100;
```

**Output:**
<img width="1227" height="462" alt="image" src="https://github.com/user-attachments/assets/2d6c17e1-d0a7-46e5-843f-5aea5e104f5a" />



**Question 3**
Write a SQL statement to change salary of employee to 8000 whose Employee ID is 105, if the existing salary is less than 5000.

Employees table

---------------
employee_id
first_name
last_name
email
phone_number
hire_date
job_id
salary
commission_pct
manager_id
department_id
For example:

Test	Result
SELECT EMPLOYEE_ID, FIRST_NAME, SALARY, PHONE_NUMBER FROM EMPLOYEES WHERE EMPLOYEE_ID=105;
EMPLOYEE_ID  FIRST_NAME  SALARY      PHONE_NUMBER
-----------  ----------  ----------  ------------
105          David       8000        590.423.4569

```sql
update Employees set salary=8000 where employee_id=105 and salary<5000;
```

**Output:**
<img width="1236" height="235" alt="image" src="https://github.com/user-attachments/assets/f7799e6d-c9da-4170-adf5-ee1ce696e6e8" />
<img width="1021" height="242" alt="image" src="https://github.com/user-attachments/assets/71dcfe65-8594-422b-b11e-077ff6ce7877" />


**Question 4**
Write a SQL statement to Update the address to '58 Lakeview, Magnolia' where supplier ID is 5 in the suppliers table.

Suppliers Table 

name               type
-----------------  ---------------
supplier_id        INT
supplier_name      VARCHAR(100)
contact_person     VARCHAR(100)
phone_number       VARCHAR(20)
email              VARCHAR(100)
address            VARCHAR(250)
For example:

Test	Result
select changes();
changes()
----------
1

```sql
update Suppliers set address='58 Lakeview, Magnolia' where supplier_id==5;
```

**Output:**
<img width="1245" height="407" alt="image" src="https://github.com/user-attachments/assets/2e850324-e5ac-42d6-9956-bcfbd12ca116" />


**Question 5**
Write a SQL query to Delete customers whose 'GRADE' is greater than 2 and have a 'PAYMENT_AMT' less than the average 'PAYMENT_AMT' for all customers, or whose 'OUTSTANDING_AMT' is greater than 8000:

Sample table: Customer

+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |
For example:

Test	Result
select changes();
changes()
----------
12

```sql
delete from Customer where (GRADE>2 and PAYMENT_AMT< (select avg(PAYMENT_AMT)from Customer)) or OUTSTANDING_AMT>8000;
```

**Output:**
<img width="1257" height="671" alt="image" src="https://github.com/user-attachments/assets/d752a588-272c-4b53-91dd-6f10e11a1478" />
<img width="1212" height="646" alt="image" src="https://github.com/user-attachments/assets/d8d83328-00fe-4687-9a60-aa848d537f9b" />



**Question 6**
```
UPDATE Student
SET department = 'CSE'
WHERE student_id = 102;

COMMIT;
```

**Output:**
<img width="926" height="381" alt="image" src="https://github.com/user-attachments/assets/831b7c0d-008b-466d-8014-97714e625208" />

**Question 7**
Write a SQL query to Delete a Specific Surgery whose ID is 3 or surgeon ID is 4.

Sample table: Surgeries
<img width="665" height="148" alt="image" src="https://github.com/user-attachments/assets/c0266a65-19ef-4fc5-bfa1-4694f0af5909" />


For example:

Test	Result
--After Deletion
SELECT * FROM surgeries;
surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28
3           3           3           2024-03-25
surgery_id  patient_id  surgeon_id  surgery_date
----------  ----------  ----------  ------------
1           1           1           2024-01-15
2           2           2           2024-02-28

```sql
DELETE FROM Surgeries where surgery_id=3 or surgery_id=4;
```

**Output:**
<img width="1232" height="805" alt="image" src="https://github.com/user-attachments/assets/2a375951-bc85-41ef-abe7-6f636d98eba5" />



**Question 8**
Write a SQL query to Delete All Doctors with a NULL Specialization

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization
For example:

Test	Result
SELECT * FROM doctors;
doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael     Brown       Pediatrics
4           Febin       Jones
doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael     Brown       Pediatrics

```sql
delete from Doctors where specialization is NULL;

```

**Output:**
<img width="1240" height="802" alt="image" src="https://github.com/user-attachments/assets/1c72c1a1-bb2e-45e2-ac03-a9bc025fcd1f" />


**Question 9**
Write a query to get all the records from EmployeePosition table who have joined in the year 2020.

EmpID

EmpPosition

DateOfJoining

Salary

1

Manager

01/05/2024

500000

2

Executive

02/05/2024

75000

 

 
 
 
 


For example:

Result
EmpID       EmpPosition  DateOfJoining  Salary
----------  -----------  -------------  ----------
1           Manager      2020-05-01     500000
2           Executive    2020-05-02     75000
1           Manager      2020-05-01     500000
2           Executive    2020-05-02     75000

```sql
select * from EmployeePosition where DateOfJoining>='2020-01-01' and DateOfJoining <= '2020-12-31';
```

**Output:**
<img width="1267" height="316" alt="image" src="https://github.com/user-attachments/assets/0a18f382-434d-4da5-a47e-2df879703801" />



**Question 10**
Write a SQL query to find customers who are either from the city 'New York' or who do not have a grade greater than 100. Return customer_id, cust_name, city, grade, and salesman_id.

Sample table: customer

 customer_id |   cust_name    |    city    | grade | salesman_id 
-------------+----------------+------------+-------+-------------
        3002 | Nick Rimando   | New York   |   100 |        5001
        3007 | Brad Davis     | New York   |   200 |        5001
        3005 | Graham Zusi    | California |   200 |        5002
For example:

Result
customer_id  cust_name     city        grade       salesman_id
-----------  ------------  ----------  ----------  -----------
3002         Nick Rimando  Chennai     100         5001
3001         Brad Guzan    London      100         5005

```sql

select * from customer where city='New York' or grade <=100;

```

**Output:**
<img width="1252" height="440" alt="image" src="https://github.com/user-attachments/assets/11f8adc0-2867-4eeb-a9aa-9d0f20b1c81e" />



## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
