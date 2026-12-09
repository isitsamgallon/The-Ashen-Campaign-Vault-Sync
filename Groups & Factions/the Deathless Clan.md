---
dg-publish: true
icon: group
Nation:
town:
aliases:
  - Zombies
  - Zombie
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
>  Alignment | Unknown |
>  Founder | Unknown |
>  Current Leader | Unknown |
>  ##### Known Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains(faction, this.file.name)
>  ```

### Overview
A group of savages, often mistaken for zombies who have the strange ability to to come backed o life after being killed. Not much is currently known about them but it is theories d that they are the victims of a curse that is very similar to the one affecting the [[Elven Cannibals]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
