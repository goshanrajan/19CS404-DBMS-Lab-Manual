# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
-- What is the count of male and female patients?

Sample table: Patients Table
<img width="1076" height="161" alt="image (3) sec" src="https://github.com/user-attachments/assets/5678a852-1fdc-4bd2-b922-905d1ad52881" />



For example:

Result
Gender      TotalPatients
----------  -------------
Female      5
Male        5




<img width="1202" height="95" alt="Screenshot 2026-12-03 141737" src="https://github.com/user-attachments/assets/d017eff4-ccba-4da2-b22a-f2f426ed3a62" />



**Output:**

<img width="1057" height="335" alt="Screenshot 2026-12-03 141815" src="https://github.com/user-attachments/assets/766629e2-f04d-4c4f-8b06-ac4b5e5755ca" />


**Question 2**
---
-- What is the total number of appointments scheduled by each doctor?

Sample table:Appointments Table
<img width="998" height="163" alt="image" src="https://github.com/user-attachments/assets/21e5b2b4-38a1-4dcb-a3e6-f630246b9e4b" />


For example:

Result
DoctorID    TotalAppointments
----------  -----------------
1           1
2           3
5           3
9           2
10          1


<img width="1242" height="65" alt="image" src="https://github.com/user-attachments/assets/4e089a03-7044-4184-b177-3c5b7156704b" />


**Output:**
<img width="872" height="572" alt="image" src="https://github.com/user-attachments/assets/f4ee702a-aaed-48be-bcca-0c1469fa1770" />



**Question 3**
---
-- What is the most common diagnosis among patients?

Sample table:MedicalRecords Table
<img width="1089" height="164" alt="image" src="https://github.com/user-attachments/assets/23dc17dc-1ccc-40c0-b178-76824891579d" />



For example:

Result
Diagnosis              DiagnosisCount
---------------------  --------------
Childhood vaccination  3



<img width="1222" height="112" alt="image" src="https://github.com/user-attachments/assets/1c758b15-6ffa-4371-82ee-aad7d7e61917" />
<img width="1217" height="60" alt="image" src="https://github.com/user-attachments/assets/220c62f5-5f7b-4725-91c2-7d6e32d798bf" />


**Output:**

<img width="1232" height="261" alt="image" src="https://github.com/user-attachments/assets/6e031fc1-8349-4e3f-9084-8c8d403162d0" />


**Question 4**
---
-- Write a SQL query to find the shortest email address in the customer table?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT   
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
name        email           min_email_length
----------  --------------  ----------------
Ravi Kumar  ravi@gmail.com  14


<img width="1207" height="71" alt="image" src="https://github.com/user-attachments/assets/feb30226-bc1f-4ef7-9568-817d591a465d" />


**Output:**
<img width="1147" height="250" alt="image" src="https://github.com/user-attachments/assets/4e57f020-a294-49b2-9e9f-54f8e5b9bf8b" />


**Question 5**
---
-- Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
avg_email_length
----------------
15.0


<img width="1207" height="46" alt="image" src="https://github.com/user-attachments/assets/70892d40-4171-4a90-a967-f846f706d04f" />


**Output:**

<img width="1232" height="257" alt="image" src="https://github.com/user-attachments/assets/fc822aaa-b69c-4aeb-9a2a-eebf40766876" />


**Question 6**
---
-- Write a SQL query to determine the number of customers who received at least one grade for their activity.

Sample table: customer

customer_id |   cust_name    |    city    | grade | salesman_id 

-------------+----------------+------------+-------+-------------

        3002 | Nick Rimando   | New York   |   100 |        5001

        3007 | Brad Davis     | New York   |   200 |        5001

        3005 | Graham Zusi    | California |   200 |        5002

 

For example:

Result
COUNT
----------
8


<img width="1257" height="35" alt="image" src="https://github.com/user-attachments/assets/d93f37dc-678f-4906-a8cb-9fff0ae11627" />


**Output:**
<img width="1212" height="237" alt="image" src="https://github.com/user-attachments/assets/c82f265f-08ce-4727-b534-09a635307144" />


**Question 7**
---
-- Write a SQL query to return the total number of rows in the 'customer' table where the city is not Noida.

Sample table: customer
<img width="668" height="138" alt="image" src="https://github.com/user-attachments/assets/ce0f5dbd-3261-4b3f-8720-3f3db18a16d9" />



 

For example:

Result
COUNT
----------
9


<img width="1232" height="60" alt="image" src="https://github.com/user-attachments/assets/c556143c-edaa-45d0-9052-16c7922cef37" />


**Output:**
<img width="1222" height="252" alt="image" src="https://github.com/user-attachments/assets/7ef9de7b-7a3c-4354-84c0-ac0b8f0e1cff" />


**Question 8**
---
-- Write the SQL query that achieves the grouping of data by age intervals using the expression (age/5)5, calculates the total salary sum for each group, and excludes groups where the total salary sum is not greater than 5000.

Sample table: customer1
<img width="992" height="173" alt="image" src="https://github.com/user-attachments/assets/700632b4-dee8-4927-b04c-993d87826f95" />



For example:

Result
age_group   SUM(salary)
----------  -----------
20          16500
25          16500


```sql
-1

select (age/5)*5 as age_group, SUM(salary) from customer1 group by (age/5)*5 having sum(salary)>5000;
```

**Output:**
<img width="1275" height="357" alt="image" src="https://github.com/user-attachments/assets/b5c107c1-d1ea-4a30-a0ab-1139f923d398" />

**Question 9**
---
--Write the SQL query that achieves the selection of category and calculates the sum of the product of price and category ID as Revenue for each category from the "products" table, and includes only those products where the total revenue is greater than 25.

Sample table: products
<img width="972" height="212" alt="image" src="https://github.com/user-attachments/assets/f4b79961-aff7-4ca4-b214-6f816978d1a5" />



For example:

Result
category_id  Revenue
-----------  ----------
1            49.5
2            126
3            79.44


```sql
1

select category_id, sum(price*category_id) as Revenue from products group by category_id having sum(price*category_id)>25;
```

**Output:**
<img width="1240" height="437" alt="image" src="https://github.com/user-attachments/assets/8755b0da-3b5c-4b09-8c53-0e5ff0adcecf" />

**Question 10**
---
-- Write the SQL query that achieves the grouping of data by age, calculates the minimum income for each age group, and includes only those age groups where the minimum income is less than 1,000,000.

Sample table: employee
<img width="1011" height="215" alt="image" src="https://github.com/user-attachments/assets/49c0f462-0460-41a4-8d3b-744c1d7aa560" />



For example:

Result
age         Income
----------  ----------
32          200000
40          350000
45          450000


```sql
1

select age,min(Income) as Income from employee group by age having min(Income)<1000000;
```

**Output:**

<img width="1247" height="447" alt="image" src="https://github.com/user-attachments/assets/ff47f621-cd03-4e55-9f6d-8467a4e42660" />



## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
