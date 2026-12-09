---
tags:
  - NPC
Nation: Lost Haven
town: Luminara
dg-publish: true
icon: npc
Status: Dead
age: Adult
race: Human
gender: Male
faction:
aliases:
  - Malachi
  - Malachi Darkthorne
role:
pronouns:
---
>[!infobox]
> 
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> Type | Stat |
>  :----: | --- |
>  Type  | NPC |
>  Pronouns | He/ Him |
>  Tiles | King |
>  Race | [[Human]] |
>  Languages | Common | 
>  Nationality | [[Lost Haven]] | 
>  Residence | [[Luminara]] | 
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | Dead |
>  Cause of Death | [[The Party]] |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |
### Overview
Malachi is the king of [[Lost Haven]] and the primary antagonist of the Freedom's Flame saga. He is an incredibly cruel man with an obsession with all things gold. He is even known for turning people into golden statues who still have the ability to think but not move. 

### Description
#### Appearance
Malachi is a slender man dressed in luxurious attire, including an ornate crown. He possesses a golden arm and has long, dark hair.

#### Personality
Malachi is an incredibly cruel man who takes great joy in hurting people he sees as lesser. To him, salvery in the harshest of conditions, where the slaves, who have often been kidnapped from their homes, is not only acceptable but necessary to maintain the lavish lifestyle of himself and the people of [[Luminara]]. 

He is known to be ruthlessly killing, maiming and experimenting on the slslaveshat live in the [[siltwater slums]]. This was most evident during the [[First Lost Haven Slave Revolt]], when he personally joined the [[Lost Haven Guards]] in quelling the rebellion and took great delight in specifically torturing and then brutally killing all of Ka1's friends in fropnt of him before 'killing' [[Kal †|Kal]] and throwing his body into the ocean. After the revolt, it was also revealed that many of the people who took part in the rebellion were maimed, for example, he ordered that [[Lull]]'s hand and leg were cut off.

By far, his most cruel act was taking [[Kal †|Kal]]'s best friend, Sara, and turning her into a monstrous cyborg that also acted as the epicentre of the Antimagic field. The machine would constantly electrocute her and force her mind to think and act in specific ways, keeping her in a state of constant fury. 

However, he takes great care of the people of [[Luminara]], seeing them as not just ordinary people but worth protecting and exerting effort to help. This was best shown when he turned them into gold to make them easier to protect when [[the party]] assaulted the palace. 

#### Intelligence
Malachi has been shown to have an incredibly keen intelligence. The best example of this was when [[Chenris Tallfellow ‡|Chenris]] analysed the process he used to turn [[Halfbie]] and [[Mordecai Reverence|Mordecai]] into gold. It was revealed that Malachi has used alchemy. This was significant because all though powerful wizards of [[Strixhaven]] believed it was possible to perform alchemy on living matter, none had been able to do it. 

It is also implied that he is responsible for turning Sara into a cyborg, a feat that would be increasingly difficult for the professors at [[Strixhaven]]. 

### Relationships,
#### Kal/ Korrigan
Malachi has a deep hatred towards [[Kal †|Kal]] because he started the rebellion, which most likely resulted in the death of many Nobles and the loss of a lot of [[money]] for him. 

#### Xekai
Before [[Xekai]]'s relationship with [[the party]] was revealed, they seemed to be close allies, sharing information and advice and having tea together. 

### History
Not much is known about Malachi before the slave revolt, or how he came into power. 

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
