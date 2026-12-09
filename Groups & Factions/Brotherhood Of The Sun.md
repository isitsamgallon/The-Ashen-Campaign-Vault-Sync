---
tags: 
Nation: 
town: 
dg-publish: true
icon: group
aliases:
  - Prince of Fire
  - The Flaming Suns
"update ":
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | HQ |
>  Alignment | Neutral(?) |
>  Founder | [[Kaelis Ignithar]] |
>  Current Leader | [[Kaelis Ignithar]] |
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains( faction, "Brotherhood Of The Sun")
>  ```
### Overview
A mysterious group that first appeared in [[Session 29]] after the fall of [[The Dawn Empire]]. Initially [[the party]] assumed they were aligned with [[Ignatius]] due to their clear flame motif. The group is actually personality cult around [[Kaelis Ignithar]], an ancient and powerful mage. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```


