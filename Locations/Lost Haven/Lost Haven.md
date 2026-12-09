---
dg-publish: true
tags:
  - Discovered
  - Tower
Nation: Lost Haven
icon: place
city type: Capital
TQ_show_tags: true
TS: Destroyed
discovery: Discovered
---

> [!infobox]
> 
> # `=this.file.name`
> ![[@LostHaven_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | [[Human]] |
>  Founder | Unknown  |
>  Previous  Leader | [[Malachi Darkthorne †]] |
>  Current Leader | Unknown/ None |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  From "Locations"
>  WHERE contains( Nation, this.file.name)
>  ```

### Overview
A nation found to the East of [[The Dawn Empire]] and the birthplace of [[Kal The Korrigan †|KA1]]. Lost haven is both the name of the nation and the city. the majority of the nation is made up of [[Siltwater Slums]] where a large slave population is housed and forced to mine coal and iron for the nation. The ruling class and the area where the noble's live is called [[Luminara]]. 

### Society
#### [[Luminara]]
Acting as the name of both the group and the city, Luminara is where the Nobel's live. They're all shown to live in lavish luxury with comfortable clothes, food and slaves for their every beck and call. Many of them are unnecessarily cruel to their slaves and those who live in the slums. They ruled by the king, [[Malachi Darkthorne †|Malachi Darkthorne]].

#### The [[Siltwater Slums]]
A large salve camp where people a kidnapped and forced to work in the mines or hunt food for the nobles. The Camp is ran by the guards with and iron fist, but [[Goblin Mafia]] also seem to have a lot of power and influence.

#### Diplomatic Relations
Lost Haven is known for not having great relations with the majority of the nations found with in the [[Verdant Peninsula]] [^1]. Due to a lot of the nations being 'unstable' with constant war and the recent destruction of key [[Other Information/The Towers|Towers]], Lost Haven prefers trading with other nations like [[Kearlin Atoll]] and those within [[The Desert]]. 

Due to [[Ehobel]]'s relation with slavery and other interactions [^2], it can be presumed that Lost Haven is interested in return to business with the nation. 

### Other Information & Trivia
- The capital has a large library
- The location of one of [[Other Information/The Towers]]

### History
6 years before the start of the campaign, a slave called [[Kal The Korrigan †|KA1]] Started the Lost Haven Slave Revolt after his mentor, [[Elandra †]] was murdered by the king. His rebellion nearly worked but the guards got the upper hand and pushed the slaves back. The majority of his friends were soon killed and he was thought to be killed when the king stabbed him in the chest and through him into the ocean.

KA1, better known now as [[Kal The Korrigan †|Kal]] (or [[Kal The Korrigan †]]), survived the attack and later returned with [[The Party]] to free all of the slaves and to destroy Lost Haven's Tower.

### NPCs From The `=this.file.name`
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "Lost Haven" 
```

### Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```

### Concept Art
![[ConceptArtForLostHaven.png]]


[^1]: This is revealed in [[Session 41]] by the guards at [[The Emerald Fort]].

[^2]: This is in reference to [[Session 43]], when [[Chenris Tallfellow ‡]] talked with a noble in [[Luminara]] who was excited about the business opportunities in [[Ehobel]] in regards to slaves.
