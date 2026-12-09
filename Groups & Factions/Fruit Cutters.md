---
dg-publish: true
tags:
  - Groups
icon: group
Nation: Uvam Dynasty
town: Uvam Dynasty
"update ": 
---
> [!infobox]
> 
> # `=this.file.name`
> ![[ImagePlaceholder.png|cover hsmall]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | Every Town in [[Uvam Dynasty]] |
>  Alignment | Various depending on the town |
>  Founder | Unknown |
>  Current Leader | Various depending on the town |
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains(faction, this.file.name)
>  ```

### Overview
A group of Samurai from the [[Uvam Dynasty]] have been tasked with finding and capturing [[Mordecai Reverence]]. First encountered in [[Session 24]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```