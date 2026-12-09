---
dg-publish: true
tags:
itemdesc: An ancient leather bound book that is not finished.
slot: Item
item: Wondrous Item
rarity: Very Rare
require: No Requirement
charges: "2"
properties:
  - Magical
  - Book
Recharge: N/A
value: " gp"
belong: Halfbie
---
> [!infobox]
> #  `=this.file.name`
> ![[the-griffons-saddlebag-tome-of-the-unknowable-wondrous-item-v0-2lbq3dx5h1og1.jpg]]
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
A book at [[Halfbie]] manged to obtain from a [[Strixhaven]] magic shop. They manged to get the book for free by telling the shop keeper they could travel with the book and research its affects and get a big discount. the shopkeeper agree. when they left the shop [[Halfbie]] then rewrote history to say they got the book for free. They have to return it [[Strixhaven]] in 6 months unless they rewrite history again. 

### Features
#### Ink of Forgotten Truths
When you write a person's name in the tome, their past **bleeds onto the pages**, revealing **a hidden fact or secret** about them.

The ink fades after 1 minute, leaving no trace.

#### Editor’s Reprieve
Once per week, you may **rewrite a minor event from the past 24 hours**, subtly **altering reality** in a way that does not contradict major events.

The rewritten event seamlessly integrates into history as if it always happened that way.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```