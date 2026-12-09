---
tags:
  - Undiscovered
Nation: The Dawn Empire
dg-publish: true
city type: Small Town
icon: place
discovery: Undiscovered
---
### Overview
A small town in [[The Dawn Empire]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```