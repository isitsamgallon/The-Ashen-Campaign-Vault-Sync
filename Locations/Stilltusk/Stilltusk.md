---
tags:
  - Undiscovered
Nation: Stilltusk
dg-publish: true
city type:
icon: place
discovery: Undiscovered
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@Stilltusk_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | Unknown |
>  Founder | Unknown |
>  Current Leader | Unknown |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  FROM "Locations" and !"Locations/Stilltusk/Stilltusk"
>  WHERE Nation = "Stilltusk" 
>  ```


### Overview
A Small nation found to the south of [[Ishnmel]]. Presumed to be home to the Orcs.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```