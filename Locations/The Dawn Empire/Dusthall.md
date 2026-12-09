---
dg-publish: true
city type: Small Village
Nation: The Dawn Empire
tags:
  - Discovered
icon: place
discovery: Discovered
---
### Overview
A town in [[The Dawn Empire]], [[Captain Junior]] is from here.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```