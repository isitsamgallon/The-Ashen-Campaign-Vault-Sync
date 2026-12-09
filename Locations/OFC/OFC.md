---
tags:
Nation: OFC
dg-publish: false
city type:
icon: place
discovery: Discovered
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@OFC_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | [[Human]] |
>  Founder | [[Caden SteelBreaker †]] & Other Lords |
>  Current Leader | [[The Party]] |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  FROM "Locations"
>  WHERE Nation = "OFC"
>  
>  ```

The OFC is a small nation found to the west of [[The Dawn Empire]]. Sometime after the events of [[The Sundering]], the [[4th Dawn vs Ehobel War]] occurred causing the people of the land to fracture from The Dawn and form The OFC after the former refused to defend them against the [[Elves]]. It is assumed that [[Caden SteelBreaker †]] also defected from The Dawn around this time but it is unclear exactly when or why this happened. Upon his defection, he became the leader of the armies and was known throughout the OFC as a powerful figure and a beacon of hope to its people.

[[Galen Verix ‡]] disdains the OFC and everything that it stands for and wished to take back the land and its people under his rule. In [[Session 06]], [[The Party]] learnt that at least part of his reasoning for wanting the land back was due to its strategic position when at war with [[Ehobel]] and its great trade routes via the seas. He went so far as to start [[The War for the OFC's Freedom|a full-scale war]] with the OFC to try and gain the land but was defeated.

### Geography 
The OFC is mostly made up of dense forests and tall spruce trees. The nation is slightly bigger than the [[Uvam Dynasty]] and is surrounded by water on all sides but one which borders with The Dawn. 

[[Chenris Tallfellow ‡]] and [[The Party]] made great use of the OFC's geography during [[The War for the OFC's Freedom]]. They used the dense woods for ambushes. Due It is surrounded by water on most sides and there only being one entrance by land, they used that entrance as a natural choke point to control their enemy's movements.  

### NPCs From The OFC
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "OFC" 

```

### Static Map
![[OFC_Map.jpg]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```