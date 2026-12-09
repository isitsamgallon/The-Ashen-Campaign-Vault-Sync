---
tags:
Nation: Ehobel
Status: Alive
dg-publish: true
icon: npc
age: Adult
race: Human
gender: Male
faction:
aliases:
role:
pronouns:
---
> [!infobox]
> 
> # 'this.file.name'
> ![[Elven_Cannibal.png]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | The Forests of [[Ehobel]] |
>  Alignment | Chaotic Evil |
>  Founder | Unknown |
>  Current Leader | Unknown |
### Overview
[[Elves]] who had gone mad, most likely due to a curse of unknown origin. They live in the lush rainforests of [[Ehobel]] and are known to make resource gathering difficult for other [[Elves]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```