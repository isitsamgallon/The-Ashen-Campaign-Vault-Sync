---
tags:
  - Undiscovered
Nation: Kearlin Atoll
town:
dg-publish: true
icon: place
city type: Unknown
discovery: Undiscovered
---

### Overview
A town found in [[Kearlin Atoll]].

### ### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```