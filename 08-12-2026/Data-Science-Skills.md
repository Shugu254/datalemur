## Data Science Skills


Link: [Datalemur](https://datalemur.com/questions/matching-skills)


Difficulty : Easy
DB Engine : MySQL

*********

## Intuition
WHERE skill IN (...)
Keep only Python, Tableau, and PostgreSQL skills.
GROUP BY candidate_id
Group skills by candidate.
HAVING COUNT(DISTINCT skill) = 3
Keep candidates who have all 3 skills.
ORDER BY candidate_id ASC
Sort candidate IDs from smallest to largest.

## Solution

```SQL
SELECT candidate_id FROM candidates
WHERE skill in ('Python', 'Tableau', 'PostgreSQL')
group by candidate_id
Having count(DISTINCT skill)=3
order by candidate_id asc;
```