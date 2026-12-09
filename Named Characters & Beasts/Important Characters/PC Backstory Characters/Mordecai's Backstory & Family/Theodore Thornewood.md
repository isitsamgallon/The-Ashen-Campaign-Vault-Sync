---
tags:
  - Important
  - NPC
Nation: Uvam Dynasty
town: Yokotori
dg-publish: true
aliases:
  - Theodore
faction: Fruit Cutters
race: Tiefling
age: Young Adult
gender: Male
icon: npc
role:
pronouns:
---
>[!infobox]
> 
> #  `=this.file.name`
> ![[IMG_3615.jpeg]]
> ###### General Information
> Type | Stat |
>  :----: | --- |
>  Type  | NPC |
>  Pronouns | He/ Him |
> Occupation | Member of the [[Fruit Cutters]] |
>  Race | [[Human]] |
> Age | 20s |
>  Languages | Common | 
>  Nationality | [[Uvam Dynasty]] | 
>  Residence | [[Yokotori]] | 
>  Family | [[Claribelle Reverence †]] (Mother), [[Robert Thornwood]] (Father), [[Mordecai Reverence]] (Sibling), Unnamed Siblings |
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | `=this.Status` |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
[[Mordecai Reverence]] 's brother, who was seen in a dream joining the [[Fruit Cutters]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
