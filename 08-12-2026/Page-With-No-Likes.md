## Page WITH no likes


Link: [Datalemur](https://datalemur.com/questions/sql-page-with-no-likes)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition
LEFT JOIN
Keep all pages, even if they have no likes.
ON P.page_id = PL.page_id
Match each page with its likes.
WHERE liked_date IS NULL
Keep only pages with no matching like record.
ORDER BY page_id ASC
Sort page IDs from smallest to largest.

## Solution

```SQL
SELECT P.page_id 
FROM pages P
Left JOIN page_likes PL
ON P.page_id=PL.page_id
where liked_date is NULL
ORDER BY page_id asc
```