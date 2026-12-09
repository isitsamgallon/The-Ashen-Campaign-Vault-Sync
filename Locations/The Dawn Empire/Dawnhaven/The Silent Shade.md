---
dg-publish: true
city type: Building
Nation: The Dawn Empire
icon: place
tags:
  - Discovered
discovery: Discovered
---
### Overview
An Inn in [[Dawnhaven]] known for being very problematic and a hot spot for the [[Ivory Crest]] to try and indoctrinate people into their ranks.  

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```