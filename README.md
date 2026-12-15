# Bank Loan Defaulter Analysis

Analysed 100 loan records to find who is most likely to default using SQL.

## Tools Used
- MySQL
- SQL - GROUP BY, CASE WHEN, Aggregate Functions, UPDATE
- Excel - For Chart

## What I Did
- Created database `bank_loan_db` and table `loans` with 100 customers (Name, CIBIL Score, Loan Amount, Status)
- Inserted 100 rows of realistic loan data
- Used `CASE WHEN` to divide customers into Low CIBIL (<650) vs Good CIBIL (>=650)
- Used `GROUP BY` + `COUNT` + `SUM` + `ROUND` to compare Default rate
- Fixed data to be realistic using `UPDATE` (Safe Update Mode off/on)
- Created CIBIL Range-wise risk analysis

## Key Insight
**Low CIBIL customers are 11x more risky than Good CIBIL customers.**

- Low CIBIL (<650): 39 customers, 29 Default = **74.4% Default Rate**
- Good CIBIL (>=650): 61 customers, 4 Default = **6.6% Default Rate**

## Other Findings
- Total Paid: 67
- Total Default: 33
- Avg CIBIL of Default customers is much lower than Paid customers
- Very Low CIBIL (<600) group has highest default risk

## Queries Used
```sql
-- 1. Total Paid vs Default
SELECT status, COUNT(*) as total_customers
FROM loans GROUP BY status;

-- 2. Low CIBIL vs Good CIBIL - Main Analysis
SELECT 
CASE WHEN cibil < 650 THEN 'Low CIBIL (<650)' ELSE 'Good CIBIL (>=650)' END AS cibil_group,
COUNT(*) as total,
SUM(CASE WHEN status='Default' THEN 1 ELSE 0 END) as defaults,
ROUND(SUM(CASE WHEN status='Default' THEN 1 ELSE 0 END)*100.0/COUNT(*),1) as default_percent
FROM loans
GROUP BY cibil_group;

-- 3. Avg Loan & CIBIL by Status
SELECT status, COUNT(*) as total,
ROUND(AVG(loan_amt),0) as avg_loan,
ROUND(AVG(cibil),0) as avg_cibil
FROM loans GROUP BY status;

-- 4. CIBIL Range Wise Risk
SELECT 
CASE 
WHEN cibil < 600 THEN 'Very Low (<600)'
WHEN cibil < 650 THEN 'Low (600-649)'
WHEN cibil < 750 THEN 'Good (650-749)'
ELSE 'Excellent (750+)' END AS range_group,
COUNT(*) as total,
SUM(CASE WHEN status='Default' THEN 1 ELSE 0 END) as defaults
FROM loans GROUP BY range_group;
