---
dg-publish: true
Nation: Off-Continent
icon: place
discovery: Discovered
---
### Overview
A place found on another continent than where the campaign is set. It was first mentioned in a note found in [[Enel Cubus †]]'s office.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```