---
tags:
  - Undiscovered
Nation: Maryhollows
dg-publish: true
city type: Capital
icon: place
discovery: Undiscovered
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@TheMerryhollows_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | [[Halflings]] |
>  Founder | Unknown |
>  Current Leader | Unknown |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  FROM "Locations" and !"Locations/The Merrihollows/The Merrihollows"
>  WHERE Nation = "Maryhollows" 
>  ```

### Overview
A nation found to the East of [[Kearlin Atoll]], The Merrihollows is a nation that entirely comprised of large corporations. Very little is known about the nation except for the fact that famed business man, [[Halos Goodbarrel]] of [[Halos Emporium]] lives there. 

### Society
Not enough information

### Geography 
Not enough information

### History
Not enough information

### Notable NPCs
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "Maryhollows" 

```

### Static Map


### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```