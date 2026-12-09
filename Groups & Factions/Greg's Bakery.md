---
dg-publish: true
tags: Groups
icon: group
aliases:
hq: Goldburrow
alignment: True Neutral
founder: Greg
leader: Greg
influence: Minor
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
A recently opened bakery on the main street of [[Blackwall]] inspired by the real-world British bakery and fast food chain, [Greggs Bakery](https://en.wikipedia.org/wiki/Greggs).

### Notable Information
They are perhaps best known for their signature product Prophetic 'Bread' a type of bread that included a fortune stamped on the bottom of the slice that had a habit of coming true in various mundane or silly ways. 

### Known Fortunes
- The rain is wet. 
- Watch out for the third spoon
- Beware of Dories 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
