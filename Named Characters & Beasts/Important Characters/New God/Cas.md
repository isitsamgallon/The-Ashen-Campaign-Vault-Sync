---
tags:
  - NPC
Nation: The Golden Fort
town: The OFC
dg-publish: true
icon: npc
Status: Alive
age: Child
race: New Gods
gender: Female
faction:
  - The Party
aliases:
  - Cas
  - Bringer of Comedy
  - Destroyer of Worlds
  - Destroyer of Soup
  - Bringer of Perfect
  - Bringer of Ye Olde Pub Down The Road
  - Destroyer of Drinks
  - Destroyer of You Two
  - Destroyer of Croissants
  - Destroyer of Cough
role: New God
pronouns: She/Her
---
> [!infobox]
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> | Type | Stat |
> | :----: | --- |
> | Type  | NPC |
> |Other Names | `=this.aliases` |
> | Pronouns | `=this.pronouns` |
> | Occupation | `=this.role` |
> | Associated Groups | `=this.faction` |
> | Race | `=this.race` |
> | Age | `=this.age` |
> | Languages | Common | 
> | Nationality | `=this.Nation` | 
> | Residence | `=this.town` | 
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
Cas is the third of the [[New Gods]] to be awaken. she is also blind. Cas looks like 5 year old girl with slight elven features. Cas seems to be some kind of [Chuunibyou](https://en.wikipedia.org/wiki/Ch%C5%ABniby%C5%8D) as the first thing she said was that she was Cas, Destroyer of worlds. 

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
