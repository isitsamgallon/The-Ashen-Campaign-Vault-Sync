---
dg-publish: true
tags: Groups
icon: group
aliases:
hq: Marcel's Crypt
alignment: Lawful Evil
founder: Marcel
leader: Marcel
influence: Minor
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
>  WHERE contains( faction, "Marcel's Clan")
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
