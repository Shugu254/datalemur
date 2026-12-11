## Cities With Completed Trades


Link: [Datalemur](https://datalemur.com/questions/completed-trades)


Difficulty : medium
DB Engine : MySQL

*********

## Intuition

The query joins trades with users, filters completed orders, counts the total orders per city, and returns the top 3 cities with the highest number of completed orders.

## Solution

```SQL
SELECT u.city, count(*) as total_orders  FROM trades t
join users u 
on u.user_id=t.user_id
where t.status='Completed'
group by u.city
order by total_orders DESC
limit 3;
```