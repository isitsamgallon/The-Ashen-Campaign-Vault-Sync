---
dg-publish: true
tags:
  - halfbieitem
itemdesc: A small mechanical compass filled with tiny rotating brass planets. The compass can be used as a spellcasting focus.
slot: Item
item: Wondrous Item
rarity: Rare
require: No Requirement
charges: "2"
properties:
  - Compass
  - Magical
Recharge: Recharges 1 charge when left out under the Moon
value: " 12,000 - 18,000 gp"
belong: Halfbie
---
> [!infobox]
> #  `=this.file.name`
> ![[o3v0jjuc18991.jpg]]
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


### Features
**Once per long rest, you may ask the compass one of the following:**
- What is the nearest source of strong magic?
- What direction leads to the nearest Planar Disturbance?
- Which way is true north?

**The compass answers by rotation, pointing, or locking it's miniature planets into a pattern. it gives direction only, not distance or detail.** 

### Recharge
**Moonlight:** The only way to recharge the compass is to put it out under the moon and let it absorb the moonlight. One night under the moon recharges the compass with one use. 
 
### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```