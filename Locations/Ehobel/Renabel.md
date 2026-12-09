---
dg-publish: true
Nation: Ehobel
tags:
  - Undiscovered
icon: place
city type: Large Town
discovery: Undiscovered
---
### Overview
A place in [[Ehobel]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```