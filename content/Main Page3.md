---
category: Main
subcategory: Dashboards, Index & ToDo
publish: true
---
```dataview 
TABLE WITHOUT ID 
key[0] AS "Category", 
key[1] AS "Subcategory", 
rows.file.link AS "Notes" 
FROM "" 
WHERE category 
GROUP BY [category, subcategory] 
SORT key[0] ASC, key[1] ASC
```
