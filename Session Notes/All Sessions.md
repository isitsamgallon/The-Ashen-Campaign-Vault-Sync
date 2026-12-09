---
dg-publish: true
---

```dataview
TABLE part as "Part", Summary
From "Session Notes" and !"Session Notes/All Sessions"
SORT number(split(file.name, "\.")[0]) DESC
```


