---
tags:
  - Tower
  - Discovered
Nation: The Deadlands
dg-publish: true
city type: Unknown/Unclear
icon: place
TS: Destroyed
TQ_show_tags: true
discovery: Discovered
---
> [!infobox]
> 
> # `=this.file.name`
> ![[@TheDeadlands_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | '[[Drow]]' |
>  Founder | Unknown  |
>  Current Leader | Unknown |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  From "Locations" and !"Locations/The Deadlands/The Deadlands"
>  WHERE contains( Nation, this.file.name)
>  ```



### Overview
A region found southeast of [[Lost Haven]] and is primarily known by [[The Party]] for creating [[Name Poison]]s and being where [[Viktor Malkovich]] is from. Not much else is currently known about it. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```