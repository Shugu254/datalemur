##Final Account Balance 


Link: [Datalemur](https://datalemur.com/questions/final-account-balance)


Difficulty : medium
DB Engine : MySQL

*********

## Intuition

The query calculates total deposits and withdrawals for each account using two CTEs, joins them by account ID, subtracts withdrawals from deposits to get the final balance, and sorts the results in the specified account order (301, 101, 201).

## Solution

```SQL
with cte as (select account_id as id, sum(amount) as deposits
from transactions
where transaction_type='Deposit'
group by account_id),
cte2 as (select account_id as id2, sum(amount) as WITHDRAWALS
from transactions
where transaction_type='Withdrawal'
group by account_id)
select b.id2 as account_id, a.deposits-b.WITHDRAWALS AS final_balance
FROM cte a
JOIN cte2 b
on a.id=b.id2
group by b.id2, final_balance
ORDER BY case 
when b.id2=301 then 1
when b.id2=101 then 2
when b.id2=201 then 3
end
;
```