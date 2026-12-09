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
  - "3443"
  - Mystic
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
> |Family | [[Seer]] (Brother) |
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
`=this.file.name` was one the original 2 [[New Gods]]  found by [[The Party]]. She was first found when [[the party]] broke into the R&D facility under the [[Golden Fort]]. `=this.file.name` was originally found guarding the two [[Dragons]], [[Renforth]] and [[Kelrin]], that were captured and used as apart of the the [[New Gods]] Project. `=this.file.name`'s role was to make sure the [[Dragons]] would be unable to escape. They did this by using magical weapons which attacked psychically and physically.

Once [[the party]] gained their trust, `=this.file.name` and their sibling spent time explaining everything they knew and even agreed to escape form the cave, together even though they knew their lifespans were very short. 

[[Viktor Malkovich|Viktor]] named them. 

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
