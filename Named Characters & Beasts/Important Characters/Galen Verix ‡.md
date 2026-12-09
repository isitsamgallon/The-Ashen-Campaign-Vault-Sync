---
tags:
  - NPC
  - Important
type: important
Nation: The Dawn Empire
town: Dawnhaven
Status: Dead
dg-publish: true
age: Adult
race: Human
gender: Male
icon: vip
faction:
  - The Dawn Empire
aliases:
  - The Emperor
role: Emperor of The Dawn Empire
pronouns: He/ Him
"":
---
> [!infobox]
> #  `=this.file.name`
> ![[Galen Verix Portrait.png]]
> ###### General Information
> | Type | Stat |
> | :----: | --- |
> | Type  | NPC |
> | Pronouns | `=this.pronouns` |
> | Occupation | `=this.role` |
> | Associated Groups | `=this.faction` |
> | Race | `=this.race` |
> | Age | `=this.age` |
> | Languages | Common | 
> | Nationality | `=this.Nation` | 
> | Residence | `=this.town` | 
> ###### Status
> | Type | Stat |
> | :----: | --- |
> | Status  | `=this.status` |
> ##### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  [[Session 15]] |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
Galen Verix is the current Emperor of [[The Dawn Empire]], currently residing in [[Dawnhaven]], in a massive palace and a known [[Perpetual]]. He is a distant relative of [[Redmund Verix †]] and like many people in The Dawn, has a particular hatred for [[Elves]] due to the ongoing tensions with [[Ehobel]]. However, if proper etiquette is followed he can show some patience. 

He is particularly renowned as an impressive fighter who fought during [[The Sundering]] as leader of one of the main factions in [[The Coalition]]. This has led to an almost obsessive personality when it comes to stopping any future attempts to bring the Gods and, more importantly, [[Ignatius]] down to [[The Amber Realms]]. It was also revealed that he was incredibly in love with [[Ashira Yelris †]], an affection that was not returned, much to his dismay. 

### Personality
When [[the party]] first met Galen, he was a mean, vindictive and incredibly racist man who did not seem to care about the welfare of his citizens or his people as long as he got what he wanted. At times he often came across as obsessive, fixating on blind loyalty and the preservation of [[Other Information/The Towers]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```

#Perpetual #ImportantCharacter #ConfirmedDead