---
tags:
  - NPC
Nation: Ehobel
town: Ishnmel
Status: Alive
dg-publish: true
icon: npc
age: Adult
race: Imp
gender: Male
faction:
aliases:
role:
pronouns:
---

### Overview
An Imp that pours the wine at the [[Wooden Hearth Inn]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```