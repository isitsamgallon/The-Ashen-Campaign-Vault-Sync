---
dg-publish: true
city type:
Nation:
  - The Dawn Empire
icon: place
aliases:
  - The Shattered Dawn
tags:
  - Discovered
discovery: Discovered
---
> [!infobox]
> 
> # `=this.file.name`
> ![[@TheDawn_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>Primary Race | [[Human]] |
>Founder | [[Redmund Verix †]] |
>Current Leader | [[Galen Verix ‡]] (Puppeteered by [[Velthis]]) |
>##### Notable NPCs
>```dataview
>List 
>from #Important
>where Nation = "The Dawn Empire" 
>```
>##### Cities & Towns 
>```dataview
>Table discovery as "Discovery Status"
>From "Locations"
>WHERE contains( Nation, this.file.name)
>```



### Overview
The home nation of the [[Human|Humans]] in [[The Amber Realms]] and led by [[Galen Verix ‡|The Emperor]], [[Galen Verix ‡]]. Galen is from a long line of Verixs who have ruled the nation for over 500 years after liberating it from the [[Dwarves]] in what came to be known as [[The Cleansing]] led by his ancestor [[Redmund Verix †]]. The Dawn was one of the magic factions that made up [[The Coalition]] during [[The Sundering]]. During this period The Dawn had a very good relationship with [[Ehobel]] after many wars. However, sometime after [[the Sundering]], the nations began to despise each other again, causing [[4th Dawn vs Ehobel War]] which sprouted the offshoot nation called The [[Organisation of Free Cities (OFC)]].

### NPCs From The Dawn
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "The Dawn Empire" 

```

### Static Map
![[The_Dawn_Empire_Map.jpg]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```