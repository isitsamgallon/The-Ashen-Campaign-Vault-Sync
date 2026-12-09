---
tags:
  - Undiscovered
Nation: Luminarch Concord
dg-publish: true
city type:
icon: place
discovery: Undiscovered
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@LuminarchConcord_New.jpg]]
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
>  FROM "Locations" and !"Locations/Luminarch Concord/Luminarch Concord"
>  WHERE Nation = "Luminarch Concord" 
>  ```


### Overview
A nation found south west of [[Ehobel]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```