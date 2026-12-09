---
tags:
  - NPC
Nation: The Emerald Fort
town: Blackwall
dg-publish: true
icon: npc
Status: Alive
age: Adult
race: Human
gender: Male
faction:
  - The Emerald Fort
  - Organisation of Free Cities (OFC)
aliases:
  - Kase, Son of Genevieve
role: Head of Defence at the OFC
pronouns: He/ Him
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
> | Family | [[Genevieve †]] (Mother) |
> | Associated Groups | `=this.faction` |
> | Race | `=this.race` |
> | Age | `=this.age` |
> | Languages | Common | 
> | Nationality | `=this.Nation` | 
> | Residence | `=this.town` | 
> | Aliases | `=this.aliases` |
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
The new leader of [[The Emerald Fort]] after the death of his mother, [[Genevieve †]]. He now leads the guards and commands the army [[Organisation of Free Cities (OFC)]]. He is known for being very noble and heroic and for being a good leader. 

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
