---
dg-publish: true
tags:
  - Discovered
Nation: Uvam Dynasty
icon: place
city type: Large Town
discovery: Discovered
---
> [!infobox]
> 
> # `=this.file.name`
> ![[@Uvam_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | [[Tiefling]] |
>  Founder | Unknown  |
>  Current Leader | None |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  From "Locations"
>  WHERE contains( Nation, this.file.name)
>  ```

A nation found to the south of [[The Dawn Empire]]. Its architecture is based on [Edo Period Japan](https://en.wikipedia.org/wiki/Edo_period). Uvam is an [Anarchist Nation](https://en.wikipedia.org/wiki/Anarchy) with many of the towns and people free to do what they want, leading to them being extremely different from one another. Long ago they all banded together under one banner and each contributed forces for a standing army.  [[Mordecai Reverence]] spent a long time in the region and has a particularly dark past associated with [[Minatota]] and its de facto leader, [[Arwen Gryffon]].

[[Uvam Dynasty]] and [[Ehobel]] share a large bridge that connects them called the [[Goldpass Bridge]] which is used for trade between the two nations. 

### Geography
Uvam is a relatively small nation found towards the south of the [[Verdant Spine]]. The land is known for its vibrant grass, gentle hills and maple trees, a unique feature only found in this nation.

### Notable NPCs
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "Uvam Dynasty" 

```
### Static Map
![[Uvam_Dynasty_Map.jpg]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```