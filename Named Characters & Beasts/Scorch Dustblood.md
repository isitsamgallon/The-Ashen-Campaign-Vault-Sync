---
tags:
  - NPC
Nation:
town:
dg-publish: true
icon: npc
Status: Alive
age: Adult
race: Fire Genasi
gender: Male
faction:
  - The Dustbloods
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
> Occupation | The Dustbloods |
>  Race | Fire Genasi |
> Age | Middle Aged |
>  Languages | Common | 
>  Nationality | [[The Desert]] | 
>  Residence | The Dustblood Estate | 
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | Alive |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
A member of the infamous Dustblood Family in [[the desert]]. 

### Description
#### Appearance
Not Enough Information

#### Personality
Scorch had a very violent personally, being quick to anger and violence. 

### Relationships
#### [[Viktor Malkovich]] 
Viktor seems to have had some form interaction with them on his travels but not much is known beyond that. 

### History
Not Enough Information

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
