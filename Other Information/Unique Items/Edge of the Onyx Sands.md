---
dg-publish: true
tags:
itemdesc: A Black Steel dagger, once belonging to the Black Cult.
slot: Hand
item: Weapon (Dagger)
rarity: Very Rare
require: Required
charges: 1
properties:
  - Finesse
  - Light
  - Thrown
Recharge: Regains 1 charge on a Long Rest
value: Unknown
attacktype: Melee
damage: 1d4+6 & 2 Necrotic Damage
damagetype:
  - Slashing
  - Piercing
  - Necrotic
belong: Aiden Knight
---
> [!infobox]
> #  `=this.file.name`
> ![[c841aeeecf3eed79d715ece960a8675c.jpg]]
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
A dagger found on the head priest of [[The Black Cult]]. [[Aiden Knight]] looted the dagger on [[The Party]]'s raid of the base. it was later revealed in [[Ashen Gods]] this dagger is actually and artefact of [[Chronovorus]]. 

### Item Description
**Desert Steel:** You receive a +2 bonus to Attack rolls you make when attacking with this Dagger. This weapon also deals an additional +2 Necrotic damage.

**Dark Return:** After throwing this dagger you may speak a command word. The dagger disperses into glittering black sand and reappears in your hand. 

**Onyx Transformation:** When you are the target of an attack, spell or ability you can use your reaction to turn yourself into a being of glittering black sand. This state has 50 hit points. You remain in this state until the start of your next turn or when the hit points are reduced to 0. During this time you can not be healed. All damage surpassing this pool of hit points is carried over to your own hit points. You can use this feature once per long rest.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```