---
dg-publish: true
tags:
  - aidenitem
itemdesc: A silver coin with no fixed face. it's image changes depending who is looking at it
slot: Item
item: Wondrous Item
rarity: Rare
require: No Requirement
charges: "1"
properties:
  - Coin
  - Magical
Recharge: Regains 1 charge on a Long Rest
value: " 12,000 - 18,000 gp"
belong: Aiden Knight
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


### Features
Coin of Many Faces: once per Long Rest, the user can flip this coin and speak the name of a humanoid you have seen with the last 24 hours. For the next 10 minutes, your face, voice and general appearance shift to resemble that person. This function is similar to [[Disguise Self]], but only for that specific person. 

A creature can see through the coin's affects upon succeeding a **DC15 Intelligence (Investigation)** check.  

### Drawbacks & Curse
This coin sometimes also copies the small mannerisms of the copied person, even if the user did not intent to imitate them. 
 
### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```