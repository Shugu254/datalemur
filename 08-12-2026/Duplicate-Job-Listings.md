## Duplicate job listing


Link: [Datalemur](https://datalemur.com/questions/duplicate-job-listings)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition
GROUP BY company_id
Group all job listings by company.
HAVING COUNT(title) > 1
Keep companies with more than one job listing.
Subquery
Creates a list of companies that have multiple job postings.
COUNT(*)
Counts how many companies are in that list.

## Solution

```SQL
SELECT count(*)  
FROM 
(select company_id
from job_listings
group by company_id
having count(title)>1) as counts;
```