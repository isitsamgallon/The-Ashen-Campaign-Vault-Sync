---
tags:
  - Undiscovered
Nation: The Forest of Rhen
dg-publish: true
city type:
icon: place
discovery: Undiscovered
---
> [!infobox]
> 
> # `=this.file.name`
> ![[@ForestofRhen_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | Unknown |
>  Founder | Unknown  |
>  Current Leader | Unknown |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  FROM "Locations" and !"Locations/The Forest of Rhen/The Forest of Rhen"
>  WHERE Nation = "The Forest of Rhen" 
>  ```
### Overview
A Large forest found to the south of [[Lost Haven]] and west of [[The Deadlands]]. Nothing is known about it currently.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
