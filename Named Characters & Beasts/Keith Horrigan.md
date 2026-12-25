---
tags:
  - NPC
Nation: The OFC
town: Blackwall
Status: Alive
dg-publish: true
icon: npc
age: Adult
race: Human
gender: Male
faction:
  - Organisation of Free Cities (OFC)
aliases:
  - Keith
pronouns: He/ Him
role: COO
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
> | Primary Residence | [[Organisation of Free Cities (OFC)|OFC]] |
> | Aliases | `=this.aliases` |
> | Status | `=this.Status` |
> | Type | NPC |
> ###### Status
> | Type | Stat |
> | :----: | --- |
> | Status  | `=this.status` |
> ##### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  | [[Session 12]] |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

### Overview 
Keith Horrigan was one of the original councillors for the [[The War for the OFC's Freedom|OFC]] and the only one willing to return and help [[The Party]] rebuild the nation after [[The War for the OFC's Freedom]]. In [[Session 12]], The Party left him in charge of the nation while they were away securing trade routes for the OFC. When the party returned to The OFC in [[Session 19]], they discovered that [[The Black Tower]] had been robbed completely of all its wealth, Horrigan had replaced all of the guards with his own and most of [[The Towers|the tower]]'s staff had been sent home early and he had not been heard from in weeks. This led the party to suspect he had made away with all of the gold. 

In reality, [[The Towers|the tower]] had been robbed by the Dwarfs of [[Fort Moldan]] through secret tunnels that led to every part of [[The Towers|the tower]]. Horrigan had hired his own guards with his own money to keep the city safe, he wanted to give the staff some time off during a particularly slow period. Horrigan himself was actually stabbed during the raid and nearly died underneath [[The Towers|the tower]] in the hidden passageways after trying to stop the Dwarfs from stealing everything.

### Trivia
- Before The Party left on their diplomatic mission, [[Chenris Tallfellow ‡]] tried to scare the councillor into being good and doing what they wanted. However, Horrigan was not scared whatsoever, even admitting that he had killed someone before so Chenris' "empty threats" did not affect him.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```