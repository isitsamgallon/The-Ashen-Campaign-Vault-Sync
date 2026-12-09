---
dg-publish: true
tags:
itemdesc: A large black Obsidian greatsword
slot: Hand
item: Weapon (greatsword)
rarity: Rare
require: No Requirement
charges: No charges
properties:
  - Heavy
  - Two-Handed
Recharge: N/A
value: " gp"
attacktype: Melee
damage: 2d6+5
damagetype: Slashing
belong: Wurinn 'Drache' Fuuldrusch
---
> [!infobox]
> #  `=this.file.name`
> ![[Pasted image 20260810130523.png]]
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
> | Attack Type | `=this.attacktype` |
> |Damage | `=this.damage` |
> | Damage Type(s) | `=this.damagetype` |  
> ##### 
> | Basic Description |
> | :----: |
> | `=this.itemdesc` |
> #####
> | Belongs To |
> | :----: |
> | `=this.belong` |



### Overview
A weapon that [[Wurinn Fuuldrusch|Drache]] looted from [[Caden SteelBreaker †]]'s corpse in the councillors hall in the [[Organisation of Free Cities (OFC)|OFC]]

### Features
You have a +2 bonus to attack and damage rolls made with this magic weapon.

Sharper than it looks  
You have bonus +5 to dmg against opponents without armor and opponents equipped with light armor.

Obliterate!  
Rolling critical hit damages opponents with additional blunt dmg 2d10.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```