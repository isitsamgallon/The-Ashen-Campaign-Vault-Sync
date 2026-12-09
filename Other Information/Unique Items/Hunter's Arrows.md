---
dg-publish: true
tags:
  - ringoitem
---

### Overview
Mysterious arrows only available to members of [[The Hunter's Society]] that have the ability to perinatally kill members of [[the Deathless Clan]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```