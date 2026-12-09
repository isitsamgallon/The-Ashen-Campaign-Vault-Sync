---
tags:
  - Discovered
Nation: Lost Haven
dg-publish: true
city type: Large Town
icon: place
aliases:
  - The Slums
discovery: Discovered
---


> [!infobox]
> 
> # `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
> Nation | [[Lost Haven]] |
>  Current Leader | [[Malachi Darkthorne †]] |
>  ##### Societal Information
>  Type | Info |
> :----: | --- |
> Population | 1000s |
> Groups | [[Goblin Mafia]] |

### Overview
The Siltwater Slums is the slave district of [[Lost Haven]], the majority of the slaves are miners but some exist as blacksmiths, hunters etc. Conditions in the slums are incredibly poor.

### Society
#### Leadership
The Slums were ran by the [[Lost Haven Guards]] with the [[Goblin Mafia]] running the [[Hunter's Quarters]]

#### Demographics
Mixed races, nothing of note.

#### Notable Residents
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "Lost Haven" and town = "The Slums"
```

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```