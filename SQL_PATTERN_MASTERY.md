


SQL Pattern Mastery --- Product-Based Interview Preparation
Objective
Develop SQL problem-solving skills through pattern recognition, business reasoning, edge-case handling, and query optimization rather than syntax memorization.

Scope: SQL only; PostgreSQL as the default dialect.
Prerequisites: SELECT, WHERE, GROUP BY, HAVING, joins, subqueries, CTEs, and window functions.
Previous SQL Marathon: on hold at Q15.
Target: 25 patterns × 5 problems + 25 mixed interview problems = 150 problems.
1. DSA vs SQL patterns
These are conceptual analogies, not exact algorithmic equivalents.

DSA pattern SQL analogue

Sliding window Rolling aggregation
Prefix sum Running total
Hashing / frequency counting Grouping and aggregation
Two pointers Adjacent-row comparison in some problems
Sorting and selection Ranking and Top-N
Set operations UNION, INTERSECT, EXCEPT
Graph traversal Recursive CTE

2. Curriculum and progress tracker
A. Core business patterns
ID Pattern SQL toolkit Business example Progress

01 Filtering WHERE, date ranges, NULL predicates Active customers in a date range 0/5

02 Aggregation GROUP BY, HAVING, COUNT, SUM, AVG Revenue per customer 0/5

03 Conditional aggregation CASE, FILTER Successful vs failed payments 0/5

04 Existence / semi join EXISTS, IN Customers with at least one order 0/5

05 Non-existence / anti join NOT EXISTS, LEFT JOIN Customers without orders 0/5

06 Deduplication ROW_NUMBER, DISTINCT Retain latest transaction version 0/5

07 Set comparison UNION, INTERSECT, EXCEPT January buyers absent in February 0/5
B. Ranking and comparison patterns
ID Pattern SQL toolkit Business example Progress

08 Top-N per group RANK, DENSE_RANK, ROW_NUMBER Top 3 products per category 0/5

09 Nth highest DENSE_RANK, subqueries Second-highest distinct transaction value 0/5

10 First / last record per group ROW_NUMBER, MAX, MIN Latest order per customer 0/5

11 Group vs overall comparison Aggregates, CTE, window aggregates Customers spending above average 0/5

12 Previous / next row comparison LAG, LEAD Compare consecutive purchases 0/5

13 Percentage contribution SUM OVER, NULLIF Category share of total revenue 0/5
C. Time-series patterns
ID Pattern SQL toolkit Business example Progress

14 Running total SUM OVER, ROWS Cumulative daily revenue 0/5

15 Rolling aggregation Window frames, calendar spine Rolling 7-day average revenue 0/5

16 Period-over-period growth DATE_TRUNC, LAG, NULLIF Month-over-month growth 0/5

17 Gaps and islands ROW_NUMBER, LAG, date arithmetic Consecutive active days 0/5

18 Missing date detection GENERATE_SERIES, anti join Dates with no transactions 0/5

19 Sessionization LAG, CASE, cumulative SUM Group events into user sessions 0/5
D. Advanced product analytics patterns
ID Pattern SQL toolkit Business example Progress

20 Cohort analysis DATE_TRUNC, aggregation Acquisition-month cohorts 0/5

21 Retention and churn Cohorts, EXISTS, date arithmetic Customers returning within 30 days 0/5

22 Funnel analysis Conditional aggregation, event ordering View → cart → purchase 0/5

23 Market basket analysis Self join, pair aggregation Frequently purchased product pairs 0/5

24 Percentile and segmentation NTILE, PERCENT_RANK, CUME_DIST, PERCENTILE_CONT Top spending customers 0/5

25 Hierarchical traversal Recursive CTE Employee-manager hierarchy 0/5
3. Learning workflow for every pattern
Understand the pattern: what, why, when, and limitations.
Recognize the pattern from business requirements.
Solve five problems: one easy, two medium, two hard.
Test edge cases: NULLs, duplicates, ties, missing records and date boundaries.
Compare alternative solutions and discuss optimization when applicable.
After all patterns, solve 25 mixed problems without pattern labels or hints.
4. Business problem-solving checklist
What is the business metric or event?
What is the expected output grain (one row per customer, order, day, etc.)?
Which tables and join keys are needed? Can joins multiply rows?
Which pattern or combination of patterns fits?
How should NULLs, ties, duplicates and missing records be handled?
Are date boundaries and denominators correct?
Can the query be simplified? Validate performance with EXPLAIN (ANALYZE, BUFFERS) when appropriate.
5. Interview question format
Question number and difficulty
Business problem
Output required
Business rules (if applicable)
Duplicate handling
Expected concepts (withhold in mixed mock interviews to avoid hints)
Expected time
Common mistake (discuss after submission if revealing it would be a hint)
No hints unless requested. Use realistic scenarios from retail, banking, healthcare, procurement, logistics, food delivery, ride sharing and streaming. Company names are illustrative, not verified interview questions.

6. Interview review format
Correct / Incorrect
Score (/10)
Mistakes and why they occur
Better industry solution
Query optimization discussion (when applicable)
Follow-up interview questions
Teacher feedback
Explain logical SQL execution order where relevant. Do not equate logical order with the physical execution plan. Do not claim a query is faster without appropriate evidence.

7. Dataset strategy
Use the existing Customers, Products and Orders tables where sufficient. Expand to a realistic e-commerce schema with OrderItems, Payments, Categories and Suppliers; add event, calendar or hierarchy tables when a pattern requires them. Include intentional ties, nullable fields, repeat purchases, missing dates, multiple items per order, customers without orders and transaction status variations. Dataset creation is a separate pending task.

8. Final milestones
Phase Problems Completed

Core business patterns 35 0
Ranking and comparison 30 0
Time-series patterns 30 0
Advanced product analytics 30 0
Mixed mock interviews 25 0
Total 150 0

Current checkpoint: Pattern 01 --- Filtering (not started).

The 25-pattern taxonomy is a proposed interview curriculum, not a universal or exhaustive SQL standard. Patterns may overlap and should be combined when business requirements demand it.





