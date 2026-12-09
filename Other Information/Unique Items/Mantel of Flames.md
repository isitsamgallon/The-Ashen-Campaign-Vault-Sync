---
dg-publish: true
belong: Mordecai Reverence
tags:
itemdesc: A long black mantel which gives off an intense heat which burns any who get too close.
slot: Back
item: Wondrous Item
rarity: Uncommon
require: No Requirement
charges: No charges
properties:
  - Magical
Recharge: N/A
value: 12,000 gp
---
> [!infobox]
> #  `=this.file.name`
> ![[Pasted image 20260810125850.png]]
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
A Cloak [[Mordecai Reverence]] bought in a [[Strixhaven]] magic shop. its a long black mantel which gives off and intense heat which burns any who get too close

### Item Description
When an enemy lands physical attack on the wear. They must roll dexterity saving throw equal to the wears spell save DC. On a failed save they take 1d6 fire damage. 

The cloak also grants the wearer resistance to fire damage. If the wearer already has resistance to fire naturally, they are now Immune to Fire Damage.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```