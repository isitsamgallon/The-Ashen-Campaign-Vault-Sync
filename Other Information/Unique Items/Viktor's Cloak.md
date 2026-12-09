---
dg-publish: true
tags:
  - viktoritem
itemdesc: A ruffled cloak of dull vulture feathers and down, lined with black fabric and connected with a vulture skull shaped clasp.
slot: Back
item: Wondrous Item
rarity: Very Rare
require: Required
charges: No charges
properties:
  - Magical
  - Cloak 
Recharge: N/A
value: Unknown
belong: Viktor Malkovich
aliases:
  - Cloak
---
> [!infobox]
> #  `=this.file.name`
> ![[CarrionShroud.png]]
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
A cloak stolen from [[Vaelrith]]'s domain by [[Viktor Malkovich]] in an attempt to cheat death. It housed one of [[Vaelrith]]'s [[herald]] within it which was the source of its ability to resurrect and interact with souls. The cloak was destroyed [[Ebis Daro]] in his raid on [[Blackwall]] in [[Session 66]] when he freed the [[herald]] so it could be added to his [[Ash Spawn]] army.
 
### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```