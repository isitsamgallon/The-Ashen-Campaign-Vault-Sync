---
tags:
  - NPC
dg-publish: true
icon: npc
age: Adult
race: Halfling
gender: Male
Status: Alive
Nation: Maryhollows
aliases:
  - Halos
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
> Occupation | Slave |
>  Race | [[Halflings]] |
> Age | Old |
>  Languages | Common | 
>  Nationality | [[The Merrihollows]] | 
>  Residence | Unknown | 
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
Halos Goodbarrel is the creator and founder of the incredibly lucrative and famous general and magic item store [[Halos Emporium]]. [[The Party]] first met Halos as a part of [[Halfbie]]'s [[money]] making scheme in [[Session 49]].

### Description
#### Appearance
Halos is described as a very old looking wizard [[Halflings|Halfling]] typically wearing ornate armour. He is also described as having a wooden eye with the symbol of a Halfling holding a wooden hammer above its head inscribed in to it. 

#### Personality
Halos Seems to be a very cooky old man that has gone slightly made with age and wealth. He seems to be mostly kind and respectful to people, if a little vain due to the amount of [[money]] he has, stating that 3000 [[Money|gold]] was merely a drop in the well. 

### Relationships
#### [[Chenris Tallfellow ‡]]
Chenris and Halos seem to have a strange or almost familiarly bond with one another that neither are able to explain. In reality this is because both character were used in a separate one shot before this champaign was even started. 

### Notable Information 
- This was [[James Absolom]] 's original character from another campaign. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```