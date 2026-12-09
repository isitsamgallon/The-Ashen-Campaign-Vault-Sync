---
dg-publish: true
tags: Groups
icon: group
"update ": 
---
### Overview
The Ashen Cult worships [[Ignatius]] as the divine flame that must purge the world to make it pure. Its followers embrace destruction as sacred, believing fire cleanses all corruption and prepares the way for rebirth. They await his promised return, spreading his doctrine through scorched earth and fanatical sacrifice.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```