---
dg-publish: true
city type: Large Town
Nation: The Dawn Empire
tags:
  - Undiscovered
icon: place
discovery: Undiscovered
---
### Overview
A town in [[The Dawn Empire]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```