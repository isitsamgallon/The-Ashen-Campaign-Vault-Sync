---
tags:
  - NPC
  - Important
type:
  - important
  - The Auditors
Status: Alive
dg-publish: true
Nation: Unknown/Unclear
town: Unknown/Unclear
age: Adult
race: Human
gender: Male
icon: vip
faction: The Auditors
aliases:
role: Member of The Auditors
pronouns: He/ Him
---
> [!infobox]
> # `=this.file.name`
> ![[Tarot_Xekai.png]]
> ###### Basic Information
> 
>  Type | Stat |
> :----: | --- |
>  Class | [[Rogue]] |
>  Subclass | Unknown |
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
> | First Mention  |  [[Session 02]] |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

### Overview
Xekai is a mysterious underworld magic user and a former member of an organisation known as [[The Auditors]]. He seems to have some form of plan for [[The Party]] but is unwilling to explain what it is. He was first introduced to [[The Party]] in [[Blackwall]] when they snuck into the councillor's offices to learn secrets that could help them in their quests. He was already in the office when they found him, looking through documents for reasons he refused to reveal. He didn't stick around long before opening a portal and escaping. 

### Notable Information
- Xekai is known to be a big authority within [[The Dawn Empire]]'s military, even foot soldiers know his wax seals and pay great respect to them. 
- He helped arrange for [[Steve Ulan|Steve]]'s prison break, sending [[Kazzin|The Black Dragon]] to help them escape.
- He is revealed to not be a morning person.
- Much later [[Obeus Yelris]] found him when they were trapped in [[The Pyramid]], he opened a portal to help them escape the collapsing pyramid. He seemed pleased that they finally dealt with [[the pyramid]] even though they were "behind schedule". Much to [[The Party]]'s dismay he refused to elaborate on what his plan was or anything else. Notably, when [[Kal The Korrigan †]] asked him about [[Ebis Daro]] and [[Akin Netch ‡]] he got incredibly angry at even the mention of Akin.
- [[Chenris Tallfellow ‡]] later asked if he was unwilling to explain anything because that's what [[The Auditors]] told him to do he said no.
- When [[Kal The Korrigan †|korrigan]] asked him, "Do you take orders from [[The Auditors]]?" he told them that was not the case

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
