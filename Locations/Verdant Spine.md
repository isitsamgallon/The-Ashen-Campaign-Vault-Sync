---
dg-publish: true
tags:
  - Display
icon: place
discovery:
---
### Overview
The name given to the mountain range in the middle of the [[Verdant Peninsula]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```