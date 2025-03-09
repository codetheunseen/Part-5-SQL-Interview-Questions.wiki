Welcome to the Part-5-SQL-Interview-Questions wiki!
## 1.How can we retrieve movie names starting with 'M' without using the LIKE function?
```sql
SELECT * FROM IMDB.MOVIE
WHERE LEFT(TITLE,1) = "M";
```

## 2.How do you find the employee with the maximum working hours?
```sql
SELECT employee_name, SUM(TIMESTAMPDIFF(HOUR, clock_in, clock_out)) AS working_hours
FROM test.Employee
GROUP BY 1
ORDER BY working_hours DESC
LIMIT 1;
```

## 3.How can you calculate the salary difference from the previous row, but only for employees with at least two salary records?
```sql
SELECT emp.employee_id
, emp.employee_name
, emp.salary
, emp.salary_date
, emp.salary - LAG(emp.salary,1) OVER (PARTITION BY emp.employee_id ORDER BY emp.salary_date) AS salary_difference
FROM (SELECT EMPLOYEE_ID AS ID, EMPLOYEE_NAME FROM test.EMPLOYEE GROUP BY 1,2 having count(employee_id)>1) AS E
INNER JOIN test.Employee EMP ON E.ID = EMP.EMPLOYEE_ID
GROUP BY 1,2,3,4;
```

## 4.How do you find the 3rd highest salary in an employee table?
```sql
SELECT *
FROM test.Employee
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

## 5.How can you compute the cumulative sum/avg of monthly sales data?
```sql
SELECT Month,sales, AVG(sales) over (order by Month)
FROM test.sales;
```