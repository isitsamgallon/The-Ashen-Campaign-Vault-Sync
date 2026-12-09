---
tags:
  - NPC
Nation: Lost Haven
town: The Slums
dg-publish: true
icon: npc
Status: Alive
age: Teenage
race: Human
gender: Female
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
>  Pronouns | She/ Her |
> Occupation | Slave |
>  Race | [[Human]] |
> Age | Teenager (14) |
>  Languages | Common | 
>  Nationality | [[Lost Haven]] | 
>  Residence | [[Siltwater Slums]] (Tent near the entrance of the mines) | 
> Condition(s) | Mute |
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | Alive |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

### Overview
First met in [[Session 41]], Misty was one of the first slaves [[the party]] met in [[Lost Haven]]. She lived in a tent within the mines of the [[siltwater slums]], and compared to most others,  lived in relatively good conditions. She notably had a very close bond with [[Tish]], the person she lives with and takes care of her. 

She was notably Mute because a guard cut out her tongue. It is currently unknown what the original reason for this action was.

### Description
#### Appearance
Misty looks like a regular 14-year-old girl, but she is a lot dirtier, skinny, and wears rags instead of regular clothing.

#### Personality
Despite the [[conditions]] in which she lives, she is exceptionally happy and can often be found smiling and laughing while playing with whatever she can find. 

She is exceptionally kind and wants to help those around her in any way possible. This is best shown when [[Kal The Korrigan †|Korrigan]] was preparing to start a second revolution. She noticed that his arms had metal burns on them, so she tried her best to make an ointment out of some of the herbs he stole from the [[goblin]] mafia. 

### Relationships,
#### Tish
[[Tish]] and Misty have an almost father-daughter bond, as she deeply cares for him. It is currently unknown how they came to be so close; they're not related by blood, but it has been implied that she was born into [[Siltwater Slums|the slums]].

#### Korrigan
[[Kal The Korrigan †|Korrigan]] cares very deeply for her safety and tries his best to ensure that she is always kept safe. 

#### Mordecai 
[[Mordecai Reverence|Mordecai]] and Misty have a sweet relationship. [[Mordecai Reverence|Mordecai]] often tries to perform magic tricks on her to distract her from anything nasty or to simply entertain her while the others are talking or walking places. Either way, she is a massive fan and has never seen someone who can do these tricks before. 


### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
