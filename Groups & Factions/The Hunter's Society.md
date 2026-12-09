---
dg-publish: true
icon: group
Nation:
town:
---
> [!infobox]
> 
> # `=this.file.name`
> ![[ImagePlaceholder.png|cover hsmall]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | HQ |
>  Alignment | Neutral |
>  Founder | Unknown |
>  Current Leader | Unknown |
>  ##### Known Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains(faction, this.file.name)
>  ```


### Overview
First mentioned [[Ringo]] in [[Session 54]], it is presumed to be some form of union or group of exclusive made up of hunters to support other hunters. 

### Notable Information
[[The Hunter's Society]] notably is the only group that has the ability to get [[Hunter's Arrows]], the only weapons that are able to permanently kill members of [[the Deathless Clan]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
