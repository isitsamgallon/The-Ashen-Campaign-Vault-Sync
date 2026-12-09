---
dg-publish: true
tags: Groups
icon: group
aliases:
hq: The Deadlands
alignment: Chaotic Evil
founder: Unknown
leader: Unknown
influence: Unknown
---
> [!infobox]
>  # `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### Basic Information
> 
> | Type | Info |
> | :----: | --- |
> | Headquarters | `=this.hq` |
> | Alignment | `=this.alignment` |
> | Founder | `=this.founder` |
> | Current Leader | `=this.leader` |
> | Influence | `=this.influence` |
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains(faction, "Crimson Vanguard")
>  ```


#INFORMATION_MISSING_OR_OUT-OF-DATE 
### Overview 


### Notable Information


### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
