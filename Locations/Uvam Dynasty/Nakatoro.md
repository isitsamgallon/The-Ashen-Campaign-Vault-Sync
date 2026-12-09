---
dg-publish: true
tags:
  - Undiscovered
Nation: Uvam Dynasty
"":
icon: place
city type: Large Town
discovery: Undiscovered
---
### Overview
A town in [[Uvam Dynasty]], its pronounced "Yakitori"

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```