---
dg-publish: true
Nation: Dwarven Empire
tags:
  - Undiscovered
  - "#Standalone"
icon: place
discovery: Undiscovered
---
### Overview
The setting for [[The Unbroken Coin - A Tale of Two Brothers]] 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```