---
tags:
  - NPC
Nation: OFC
town: Blackwall
dg-publish: true
icon: npc
Status: Alive
age: Adult
race: Human
gender: Male
faction:
  - Mage's Guild
aliases:
role:
pronouns:
---
>[!infobox]
> 
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> Type | Stat |
>  :----: | --- |
>  Type  | NPC |
>  Pronouns | He/ Him |
> Occupation | Wizard |
>  Race | [[Human]] |
> Age | Adult |
>  Languages | Common | 
>  Nationality | [[Organisation of Free Cities (OFC)]] | 
>  Residence | [[Blackwall]] | 
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | Alive |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
A wizard found in the mages guild of [[Blackwall]] who specialise in using illusion magic to help make people feel better without actually healing them. he is considered one of the more insane member, working in the basement on the same corridor and the necromancer and [[Agolin Winterbor]]. He was first met when [[Halfbie]] was looking for a cure to their depression after [[Lost Haven]]. 


### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
