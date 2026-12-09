---
dg-publish: true
tags: Groups
icon: group
aliases:
hq: The Golden Fort
alignment: Lawful Evil
founder: Captain Red Beard
leader: Captain Red Beard
influence: Global
---
> [!infobox]
>  # `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### Basic Information
> 
> | Type | Info |
> | :----: | --- |
> | Headquarters | `=this.hq` |
> | Alignment | `=this.alignment` |
> | Founder | `=this.founder` |
> | Current Leader | `=this.leader` |
> | Influence | `=this.influence` |
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains( faction, this.file.name)
>  ```



### Overview
A fleet of pirates, a very old fleet that owns immeasurable riches. They control the seas and especially the area around [[Snowport]]. The captain of the fleet is known as [[Captain Red Beard]].

The first mentioned near the start of the campaign in [[Session 00]] as a potential way to get out of the [[Organisation of Free Cities (OFC)|OFC]]. Then they were later mentioned by the family found in the [[The Black Woods]] and indirectly caused the creation of [[The Ethertwist Haunter]], however they are unaware of this fact.

They made their first appearance when [[the party]] attempted to travel to [[Ehobel]] to make a trade deal. One of their members zip lined down from a flying ship, demanding protection money. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```