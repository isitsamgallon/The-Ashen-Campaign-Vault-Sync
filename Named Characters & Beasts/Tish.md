---
tags:
  - NPC
Nation: Lost Haven
town: The Slums
dg-publish: true
icon: npc
Status: Dead
age: Adult
race: Human
gender: Male
faction:
aliases:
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
> Occupation | Slave |
>  Race | [[Human]] |
> Age | Middle aged |
>  Languages | Common | 
>  Nationality | [[Lost Haven]] | 
>  Residence | [[Siltwater Slums]] (Tent near the entrance of the mines) | 
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | `=this.Status` |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

### Overview
First met in [[Session 41]], Tish was one of the first slaves [[the party]] met in [[Lost Haven]]. He lived in a tent within the mines of the [[siltwater slums]], and compared to most others, he lived in relatively good [[conditions]]. He notably had a very close bond with [[Misty]], the person he lives with. 

Tish was later killed by [[Lorwyn]], in a deal she made with [[Kal The Korrigan †|Korrigan]] to put someone in his place when he was turned into a golden statue during [[The Party]]'s fight with [[Malachi Darkthorne †]].

### Description
#### Appearance
Tish is described as quite a plain-looking person. Like most of the slaves in [[Lost Haven]], he is constantly covered in dirt and grime and only wears rags. 

#### Personality
When [[The Party]] first met Tish, he seemed very kind but extremely apathetic. This is most likely due to the guards slowly grinding down his willpower. He was also there for the [[First Lost Haven Slave Revolt]], where he watched everyone get crushed and mutilated for engaging in the revolt. 

As he gets to know [[the party]], it seems like their evolutionary sentiment rubbed off on him. He is seen getting much more involved and even helping [[the party]] enact their revolt by offering advice and useful information. 

Tish's kindness was evident from the start. As soon as [[the party]] awoke in the [[siltwater slums]], he was there to help by offering them advice and answering their barrage of questions. He is also exceptionally kind towards [[Misty]], often prioritising her safety and comfort over his own. The best example of his kindness and selflessness was when the Church of [[Ignatius]] gave [[the party]] some extra rations. They offered to split some with him, but he initially refused. After they wouldn't take no for an answer, he gave [[Misty]] a large portion of his.

### Relationships
#### Misty
Tish and [[Misty]] have an almost father-daughter bond, as he clearly cares for her very deeply. It is currently unknown how they came to be so close; they're not related by blood, but it has been implied that she was born into [[Siltwater Slums|the slums]]. 

#### Kal
It is clear from the beginning, when he was unaware that [[Kal The Korrigan †|Korrigan]] was Ka1 from the revolt, that he respected him for at least trying to stand up for what was right. However, he hated how difficult the first slave revolt made his life after [[Kal †|Kal]]'s alleged death. He thought the name was more trouble than it was worth. 

### History
Not much was known about Tish before [[the party]] met him during the Freedom's Flame Saga. However, it was revealed that he was still a slave six years ago, when the first revolution occurred. He was a member of a small faction that refused to get involved. 

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
