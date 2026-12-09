---
tags:
  - Undiscovered
Nation: Luminarch Concord
dg-publish: true
city type: Town
icon: place
discovery: Undiscovered
---

### Overview
A place in the [[Luminarch Concord]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```