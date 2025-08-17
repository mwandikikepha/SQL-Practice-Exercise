# SQL-Practice-Exercise
Some SQL questions entailing core SQL concepts, Advanced SQL techniques, Query Optimization &amp; Execution plans and Data Modeling
```sql
-- Q1: Write a SQL query to list all customers located in Nairobi. Show only full_name and location.
select full_name, location from customer_info
where location = 'Nairobi';

-- Q2: Write a SQL query to display each customer along with the products they purchased. Include full_name, product_name, and price
select ci.full_name, p.customer_id, p.product_name, p.price 
from products p
join customer_info ci on p.customer_id = ci.customer_id 
order by customer_id;

-- Q3: Write a SQL query to find the total sales amount for each customer. Display full_name and the total amount spent, sorted in descending order.
select ci.full_name, sum(s.total_sales) as total_spend
from customer_info ci
join sales s on ci.customer_id = s.customer_id
group by ci.full_name
order by total_spend desc;

-- Q4: Write a SQL query to find all customers who have purchased products priced above 10,000.
select ci.customer_id, ci.full_name, p.product_id, p.price
from products p 
join customer_info ci on p.customer_id = ci.customer_id
where price > 1000
order by customer_id;

-- Q5: Write a SQL query to find the top 3 customers with the highest total sales.
select full_name, s.customer_id, s.total_sales
from sales s
join customer_info ci on s.customer_id = ci.customer_id 
order by total_sales desc
limit 3;

-- Q6: Write a CTE that calculates the average sales per customer and then returns customers whose total sales are above that average.
-- with customer_averages as (
-- select ci.customer_id, ci.full_name, avg(s.total_sales) as average_sales
-- from customer_info ci 
-- join sales s on ci.customer_id = s.customer_id 
-- group by ci.customer_id
)

-- Q7: Write a Window Function query that ranks products by their total sales in descending order. Display product_name, total_sales, and rank.
select p.product_name, s.total_sales,
dense_rank () over (order by total_sales desc) as ranking_sales
from sales s
join products p on s.product_id = p.product_id
order by ranking_sales;

-- Q8: Create a View called high_value_customers that lists all customers with total sales greater than 15,000.
create view high_value_customers as
select ci.customer_id, ci.full_name, sum(s.total_sales) as sales_total
from customer_info ci 
join sales s on ci.customer_id = s.customer_id 
group by ci.customer_id 
having sum(s.total_sales) > 15000
order by sales_total;
select * from high_value_customers;

-- Q9: Create a Stored Procedure that accepts a location as input and returns all customers and their total spending from that location
create procedure Location_Spending (in loc varchar(50))
begin
	select ci.full_name, sum(total_sales) as total_spend, ci.location
	from customer_info ci
	join sales s on ci.customer_id = s.customer_id
	where location = loc
	group by ci.customer_id, ci.full_name, ci.location
	order by total_spend desc;
end;
call Location_Spending('Kisumu');

-- Q10: Write a recursive query to display all sales transactions in order by sales_id, along with a running total of sales.

-- Q11: The following query is running slowly: SELECT * FROM sales WHERE total_sales > 5000;
--      Explain two changes you would make to improve its performance and then write the optimized SQL query.
      
          -- Avoiding select *. If you only choose the columns you need, eg total_sales & sales_id the program will be faster
          -- Adding an index. It is a structure that makes it easier to check rows in a colum

select sales_id, product_id, total_sales
from sales 
where total_sales > 5000;

-- Q12: Create an index on a column that would improve queries filtering by customer location, then write a query to test the improvement
create index index_location
on customer_info(location);

-- query to test the improvement
select customer_id, full_name, location
from customer_info
where location = 'Kakamega';

explain select customer_id, full_name, location
from customer_info
where location = 'Kakamega';

-- Q13: Redesign the given schema into 3rd Normal Form (3NF) and provide the new CREATE TABLE statements.
-- stores customer info only
create table customers
(
customer_id int,
full_name varchar(90),
location varchar(90)
);
-- stores product info only
create table products_updated
(
product_id int,
product_name varchar(90),
price float
);
-- links customers, products_updated and sales_updated
create table sales_updates
(
sales_id int,
total_sales float,
customer_id int,
product_id int
);

-- Q14: Create a Star Schema design for analyzing sales by product and customer location. Include the fact table and dimension tables with their fields

-- Q15: Explain a scenario where denormalization would improve performance for reporting queries, and demonstrate the SQL table creation for that denormalized structure.
-- lets say we have the data we're using now, all arranged in tables with their specific columns. Denormalization now combines all those tables into one table wwith all columns.
-- By doing this we are avoiding complex scenarios such as joins, and by doing this, reading queries and output is much faster.
```














