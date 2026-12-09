---
tags:
  - Undiscovered
Nation: Kearlin Atoll
dg-publish: true
city type: Capital
icon: place
discovery: Undiscovered
---

### Overview
A town found in [[Kearlin Atoll]].

### Notable Information 
- Judging from the map, it is assumed this is the capital of the nation

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```