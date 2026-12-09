---
tags:
  - NPC
  - Important
Nation: The Emerald Fort
town: The Emerald Fort
type:
  - important
Status: Alive
dg-publish: true
age: Adult
race: Human
gender: Female
icon: vip
faction:
  - The Emerald Fort
  - The Party
aliases:
role: Mercenary
pronouns: She/ Her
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
> | Relationship | [[Wurinn Fuuldrusch]] (Boyfriend) |
> ###### Status
> | Type | Stat |
> | :----: | --- |
> | Status  | `=this.status` |
> ##### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

### Overview
She is [[Wurinn Fuuldrusch]]'s lover from [[The Emerald Fort]]. When they first met, Drache was a part of [[The Tulan Fort]] and would sneak out, abandoning post sometimes, to go see her. 

### Notable Information
- For a long time not much was known about her until Drache talked with [[Genevieve †]] and learned that she was last spotted heading for Tulan, not aware he was in the [[Organisation of Free Cities (OFC)|OFC]] with [[The Party]] at the time.
- In [[Session 23]], Drache was finally able to free her from Tulan by sneaking into the fort at night. They found her hung upside down in a torture room, beaten and bloodied. 
- Although she had been tortured for possibly a long time, she still had her old sarcastic humour and seemed to be in high spirits. She was shackled with magical cuffs, that required a key to open them so the party left to find the key and free her. However, along the way [[Damascus Klyn †]] and [[Vormomli Bronzehand]], were spotted heading to the torture chamber and discussing how they wanted to kill her. 
- They sent [[Mordecai Reverence]] to investigate but lost contact with the [[Tiefling]] soon after and entered themselves to find both Mordecai and Emmeline unconscious on the floor and Klyn waiting for a duel. After a long drawn-out battle, Drache managed to beat his old boss and save both of them. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```