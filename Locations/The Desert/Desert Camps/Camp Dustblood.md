---
tags:
  - Undiscovered
Nation: The Desert
dg-publish: true
city type: Camp
icon: place
discovery: Undiscovered
---

### Overview
One of the camps found in [[the Desert]] and most likely the home town to the Dustblood Family. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```