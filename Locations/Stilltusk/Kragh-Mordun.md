---
tags:
  - Undiscovered
Nation: Stilltusk
dg-publish: true
city type: Capital
icon: place
discovery: Undiscovered
---
### Overview
The capital of [[Stilltusk]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```