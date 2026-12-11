## Average Review Ratings


Link: [Datalemur](https://datalemur.com/questions/sql-avg-review-ratings)


Difficulty : medium
DB Engine : MySQL

*********

## Intuition

The query extracts the month from the submission date, calculates the average star rating for each product per month, rounds it to 2 decimal places, and sorts the results by month and product ID in ascending order.

## Solution

```SQL
SELECT extract(month from submit_date) as months, product_id, round(avg(stars),2) as avg_stars
FROM reviews
group by months, product_id
order by months , product_id;
```