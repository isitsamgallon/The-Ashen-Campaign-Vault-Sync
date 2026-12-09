---
dg-publish: true
tags:
  - NPC
  - Important
Nation: Uvam Dynasty
town: Minatota
Status: Alive
age: Adult
race: Half-Elf
gender: Male
icon: vip
faction:
  - N/A
aliases:
  - Arwen
role: Pimp
pronouns: He/ Him
---
> [!infobox]
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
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
> | First Mention  |  [[Session 08]] |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

Arwen is a very obese half-elf, who was first mentioned by [[Cindy]] and is the owner of the [[Nightshade's Crown]] in [[Minatota]]. In his office, there are many pictures of [[Mordecai Reverence]] with his eye cut out. There are many dead [[Tiefling]]s under the pictures, written above them, presumably in their blood "Mordecai stole my heart". 

Arwen is known to have worked with the [[Goblin Mafia]] but it is unknown to what end. He had also kidnapped [[Terence Witherfeather]] and was forcing him to rob the clients of the Nightshade's Crown 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```