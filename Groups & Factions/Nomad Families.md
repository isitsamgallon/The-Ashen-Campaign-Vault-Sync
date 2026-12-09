---
dg-publish: true
icon: group
Nation: The Desert
town: 
"update ": 
---
> [!infobox]
> 
># `=this.file.name`
> ![[Bedine_and_D'tarig.webp|cover hsmall]]
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains(faction, this.file.name)
>  ```


### Overview
Large families that live in [[The Desert]]. The families often have enough wealth and power to own military forces to defend their villages. It is not currently known how many families their are or what they're like. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```