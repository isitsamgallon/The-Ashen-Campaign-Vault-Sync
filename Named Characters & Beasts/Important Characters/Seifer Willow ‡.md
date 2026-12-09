---
tags:
  - NPC
  - Important
Status: Alive
dg-publish: true
Nation: The Desert
town: Unknown/Unclear
age: Adult
race: Herald
gender: Female
icon: vip
faction:
aliases:
  - Seifer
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
> Occupation | General in [[Ignatius]]' Army (Previous)|
>  Race | [[Human]] |
> Age | 100s of Years Old |
>  Languages | Common | 
>  Nationality | [[The Desert]] | 
>  Residence | [[Mordecai Reverence]]'s Mind | 
> Family | [[Kaelin †]] (Girlfriend) | 
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | Dead (Previously), Possession of another body (Current) |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |

### Overview
Seifer was previously a high-ranking Tactician and General in [[Ignatius]]' Army during [[the Sundering]]. She died during a particular fierce battle during the war. Many of her followers venerated her and even put her on a par with [[Ignatius]] himself. This constant belief manifested as her soul gaining greater powers. She was eventually sealed inside a crown kept on [[Itone Isles|Itone]], until Moredcai touched it and she came to possess them. 

### Description
#### Appearance
Seifer was briefly described in [[Session 32]] as a medium-sized woman with dark hair and skin, wearing long beige robes.

#### Personality
Seifer was quite manipulative, making it difficult to track down his true personality. 

To [[Mordecai Reverence|Mordecai]], they often come across as a fair and wise leader who sometimes opts for violence quicker than they would. There are many instances where he gave incredibly sound advice that helped [[Mordecai Reverence|Mordecai]] and the rest of [[the Party]] survive. More recently, she even opened up about her life before [[the Sundering]] and how her family was massacred by the infamous Dustblood Family. 

To the rest of [[the Party]], she often appears as a cold, calculating, and violent person, obliterating her opponents to nothing more than a crisp, then holding [[Mordecai Reverence|Mordecai]] hostage to ensure no one finds out what happened. 

### History
She faced off against [[General Midus †]] many times on the way. She was said to be a brutal commander who would sacrifice anything to achieve her lord's goals. At one point, she was told to use massive fiery explosions that destroyed not only [[The Coalition]]'s forces but also her [[Ash Spawn]] forces. She devised a plan to lure [[The Coalition]] forces into a trap. Her [[Ash Spawn]] huddled closely around her, forming a living shield of fiery death. As [[The Coalition]] army encircled them, Seifer unleashed the full power of [[Ignatius]], sacrificing herself and her comrades to obliterate the enemy. 
Seifer Willow ‡ was responsible for the torching of [[Emberfall]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```