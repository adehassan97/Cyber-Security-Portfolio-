# SQL | Apply Filters to SQL Queries

**Status:** In progress  
**Learning source:** Google Cybersecurity Professional Certificate — Course 4  
**Activity:** Apply filters to SQL queries

## 1. Objective

Practice using SQL filtering conditions to retrieve relevant records during security-related investigations. The activity focuses on filtering login-attempt and employee data.

This page is a project scaffold. It does not claim that queries have been run or that the activity is complete.

## 2. Concepts being practiced

- `WHERE` to filter rows
- `AND` to require multiple conditions
- `OR` to match either condition
- `NOT` to exclude matching records
- `LIKE` to match text patterns
- Date, time, and text comparisons

## 3. Investigation tasks

Record the query used, explain each condition, and add the result or a redacted screenshot after running it in the course lab.

| # | Investigation task | Query / evidence |
|---|---|---|
| 1 | Retrieve failed login attempts after 18:00 | Pending |
| 2 | Investigate login attempts on the specified dates | Pending |
| 3 | Identify login attempts outside Mexico | Pending |
| 4 | Find Marketing employees in the East building | Pending |
| 5 | Retrieve employees in Sales or Finance | Pending |
| 6 | Identify employees outside the IT department | Pending |

## 4. Query write-up template

For each task, document:

**Question:** What information are you trying to retrieve?

**SQL query:**
```sql
-- Add your verified query here
```

**Explanation:** Explain the table, selected columns, and each filter condition in your own words.

**Result:** Summarize what the lab returned. Do not invent row counts or results.

**Security relevance:** Explain how this query could help an analyst investigate activity or narrow a dataset.

## 5. Validation checklist

- [ ] Queries use the correct table and column names from the lab
- [ ] AND / OR / NOT logic is checked, using parentheses where needed
- [ ] Date and time values match the lab's format
- [ ] Each query has been executed successfully
- [ ] Explanations accurately describe the query
- [ ] Screenshots show the query and relevant output without sensitive data
- [ ] Final summary reflects the actual results

## 6. Key takeaway

SQL filters help analysts reduce large datasets to records relevant to an investigation. Incorrectly combined logical conditions can produce misleading results.

---

**Next step:** Complete the six tasks in the Coursera lab, then replace each “Pending” entry with your own verified query, explanation, and evidence.
