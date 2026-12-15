# Bank Loan Defaulter Analysis

Analysed loan data to find who is most likely to default using SQL.

## Tools Used
- MySQL
- SQL - GROUP BY, CASE WHEN, Aggregate Functions
- Excel - For Chart

## What I Did
- Created `loans` table with 10 customers (Name, CIBIL Score, Loan Amount, Status)
- Used `CASE WHEN` to divide customers into Low CIBIL (<650) vs Good CIBIL (>=650)
- Used `GROUP BY` + `COUNT` + `AVG` to compare Default rate

## Key Insight
**Low CIBIL customers defaulted 35% more than Good CIBIL customers.**
- Low CIBIL (<650): 5 customers, 5 Default
- Good CIBIL (>=650): 5 customers, 0 Default

## Queries Used
```sql
-- Total Default vs Paid
SELECT status, COUNT(*) FROM loans GROUP BY status;

-- Low CIBIL vs Good CIBIL Default Rate
SELECT CASE WHEN cibil < 650 THEN 'Low CIBIL' ELSE 'Good CIBIL' END AS grp,
COUNT(*) as total,
SUM(CASE WHEN status='Default' THEN 1 ELSE 0 END) as defaults
FROM loans GROUP BY grp;

-- Avg Loan by Status
SELECT status, AVG(loan_amt) FROM loans GROUP BY status;
