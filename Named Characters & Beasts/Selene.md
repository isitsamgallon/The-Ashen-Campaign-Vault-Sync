---
tags:
  - NPC
Nation: The Deadlands
town: La Garde De Nuit
dg-publish: true
icon: npc
Status: Alive
age: Unknown
race: Vampire
gender: Female
faction:
aliases:
role: Vampire Nobel
pronouns: She/Her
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
> | First Mention  |  [[Session 38]] |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |



### Overview
 The [[Vampire]] noble first seen in [[Session 38]] when [[Halfbie]] unexpectedly became the barer of [[Vaelrith]]. She then later apperaer when [[the party]] was sournouned by the [[Crimson Vanguard]] in [[Session 68]]. She was killed by the battle company after [[Halfbie]] cast [[geas]] on her to make her help them. 

### Description
#### Appearance
She wears a long red satin dress. she has black hair with a tiara with a blood vile pendent attached to it. She rides a large skeletal horse

#### Ability
She has a the unique ability to quickly analysis the magic she sees and create the perfect counter to each spell as long as she has the time to properly figure it out first. She first showed this ability in [[Session 68]] when she was able to walk straight through [[Halfbie]]'s [[Leomund's Tiny Hut]] with ease.

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
