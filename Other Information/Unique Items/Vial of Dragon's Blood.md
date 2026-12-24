---
dg-publish: true
tags:
itemdesc: A vial of golden dragon's blood. Can be used in alchemy or drunk immediately
slot: Hand
item: Wondrous Item
rarity: Very Rare
require: No Requirement
charges: No charges
properties:
  - Potion
Recharge: N/A
value: Unknown
belong: Viktor Malkovich
quantity: 2/3
---
> [!infobox]
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> | Type | Info |
> | :----: | :---: |
> | Type  | `=this.slot` (`=this.item`) |
> | Rarity | `=this.rarity` |
> | Attunement | `=this.require` |
> ##### Usage
> | Type | Info |
> | :----: | :---: |
> | Charges | `=this.charges` |
> | Properties | `=this.properties` |
> | Recharge | `=this.Recharge` |
> | Value | `=this.value` | 
> ##### 
> | Basic Description |
> | :----: |
> | `=this.itemdesc` |
> #####
> | Belongs To |
> | :----: |
> | `=this.belong` |



### Overview
One of 3 vials of golden blood taken from [[Auric Thalassar]] after [[the party]] defeated him. [[Issac Bennett]] later revealed that drinking the blood would give the drinker nnear-infiniteamounts of magic for no longer than 3 seconds. it would most likely destroy the body of the user however. 
 
### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```