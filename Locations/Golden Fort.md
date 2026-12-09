---
dg-publish: true
Nation: Snowport
icon: place
discovery: Discovered
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@TheGoldenFort_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | Unknown |
>  Founder | Unknown |
>  Current Leader | Unknown |


### Overview
Not much is known about this location, It could be connected to [[The Golden Fleet]]. Found by looking at the map.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```