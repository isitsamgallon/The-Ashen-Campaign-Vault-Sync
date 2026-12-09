---
dg-publish: true
Nation: Ehobel
tags:
  - Discovered
icon: place
city type: Small Village
discovery: Discovered
---
### Overview
A small town in [[Ehobel]] where [[The Party]] first landed.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```