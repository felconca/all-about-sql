# The Rule

Anything outside a derived table/subquery = filters AFTER the full scan.
Anything inside = filters BEFORE rows are even selected.

```sql
-- OUTSIDE (bad) - builds full temp table first
FROM (
    SELECT * FROM possales_details  -- scans everything
) AS subquery
WHERE subquery.centerRIDpbr != 35  -- too late, damage done
```

```sql
-- INSIDE (good) - filters during scan
FROM (
    SELECT * FROM possales_details
    WHERE centerRIDpbr != 35        -- filters early, less rows
) AS subquery
```

---

## How to audit your other queries

Look for this pattern in your codebase — any query where:

```sql
-- 1. Subquery/derived table with no WHERE or minimal WHERE
FROM (
    SELECT ... FROM big_table
) AS subquery

-- 2. The real filters are outside
WHERE subquery.something = x
AND pos.something = y
```

Common places this hides in your code based on what I've seen:

- `summaryCS()` — already found
- Any query using `UNION ALL` as a derived table
- Any report/summary query grouping across large tables like `possales_details`

---

### Quick checklist when writing queries

```
1. Does my subquery join to another table?
   → Move that JOIN inside the subquery

2. Are my WHERE filters referencing a joined table?
   → Move those filters inside too

3. Am I using UNION ALL?
   → Each branch should have its own filters + joins

4. Is my GROUP BY column in the SELECT?
   → Yes → fine, No → add it or you'll get ONLY_FULL_GROUP_BY errors
```

##### The core habit is: filter as early and as deep as possible — the fewer rows that bubble up through each layer, the faster the query.
