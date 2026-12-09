---
dg-publish: true
Nation: The Desert
tags:
  - Undiscovered
icon: place
city type: Unknown
discovery: Undiscovered
---
> [!infobox]
> 
> # `=this.file.name`
> ![[@TheDesert_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | Unknown |
>  Founder | Unknown  |
>  Current Leader | None |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  FROM "Locations" and !"Locations/The Desert/The Desert"
>  WHERE contains( Nation, this.file.name)
>  ```
### Overview
A large desert is found to the south of [[the Dawn Empire]] and [[Ehobel]]. This Desert is home to [[Ember Peak]], where [[Ignatius]] was first able to enter [[the Amber Realms]], thanks to [[The Ashen Cult]]. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```