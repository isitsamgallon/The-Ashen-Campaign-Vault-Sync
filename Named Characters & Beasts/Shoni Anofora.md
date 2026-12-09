---
tags:
  - NPC
  - Important
Nation: The Desert
town: Camp Sophia
dg-publish: true
icon: npc
Status: Alive
age: Adult
race: Human
gender: Female
aliases:
  - Shonni
  - Shoni
role: Possession Specialist
pronouns: He/ Him
faction:
---
> [!infobox]
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> | Type | Stat |
> | :----: | --- |
> | Type  | NPC |
> | Pronouns | `=this.pronouns` |
> | Occupation | `=this.role` |
> | Race | `=this.race` |
> | Age | `=this.age` |
> | Languages | Common | 
> | Nationality | `=this.Nation` | 
> | Residence | `=this.town` | 
> | Relationships | [[Viktor Malkovich]] (Husband (Estranged)) |
> ###### Status
> | Type | Stat |
> | :----: | --- |
> | Status  | `=this.status` |
> ##### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |



### Overview
The possession expert first showing [[Aiden Knight]] 's trial in the [[Feywild]] in [[Session 34]]. [[Aiden Knight]] currently wants to finder to see if she can reverse his possession. She was also late revealed to be married to [[Viktor Malkovich]]. She is known for being against the gods much live her husband. 

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
