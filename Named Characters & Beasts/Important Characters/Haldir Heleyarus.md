---
tags:
  - NPC
  - Important
type:
  - important
Nation:
  - Strixhaven
town: Strixhaven Residential Area
Status: Alive
dg-publish: true
age: Adult
race: Human
gender: Male
icon: vip
faction: Strixhaven
aliases:
  - Haldir
role: Headteacher at Stixhaven University
pronouns: He/ Him
---
> [!infobox]
> #  `=this.file.name`
> ![[Haldir Heleyarus portrait.png]]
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
> | Relationship | [[Professor Varitan Leotoris †]] (Employee), [[Chenris Tallfellow ‡]] (Former Student) |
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
Haldir Heleyarus  is a figure of profound magical ability and immense age, responsible for maintaining the global portal network and the magical protections of Strixhaven. 

### Description
Haldir Heleyarus is an archmage of nearly god-like power, described as being second only to the dragons in terms of magical might. He is the headmaster of Strixhaven and is responsible for operating the complex magics that protect [[The Towers|the tower]] housed there and maintain the global portal network that is vital for many factions. Without him, it is suggested that many places would collapse. However, his immense power comes at a cost; he has been dying for the last 5,000 years, and his body can no longer handle the strain of his own abilities.

#### Personality
Haldir presents himself as a pragmatic and calculating individual, often speaking in a matter-of-fact tone. He views the world through a lens of necessity, believing that the greater good requires difficult, even ruthless, decisions. He is not portrayed as malevolent but rather as someone who has grown weary over millennia and is focused on his own survival to continue his vital work. He shows a degree of respect for intellectual equals, engaging in a petty rivalry with Chenris Tallfellow of magical chess, whom he refers to as "my boy." Despite his power, he prefers to use persuasion rather than force, asking for permission and offering choices, even as he manipulates situations to achieve his desired outcome.

#### Appearance
Haldir's physical appearance is not described in great detail, but he is known to manifest before the party as a booming voice in their heads. When he appears in person, he does so through a complex magic circle, suggesting a form that is perhaps more ethereal or projected than fully corporeal. He is referred to as "Dr Heleyarus" by Chenris, indicating he holds a scholarly title.

### Notable Information
Haldir Heleyarus is the headmaster of Strixhaven and is responsible for maintaining the global portal network that is vital for the world's infrastructure. He has been dying for centuries due to his body's inability to contain his immense magical power. He seeks the body of a New God as a vessel to contain his power and extend his life. He is a rival and former teacher of Chenris Tallfellow, with whom he shares a complex history. He is also known to Xekai, who has advised him on how to interact with the party.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
