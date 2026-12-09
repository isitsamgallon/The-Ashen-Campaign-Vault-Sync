---
tags:
  - NPC
Nation: The Golden Fort
town: The Golden Fort
dg-publish: true
icon: npc
Status: Alive
age: Adult
race: Human
gender: Female
faction:
  - The Golden Fleet
aliases:
  - Astra
pronouns: She/ Her
role: 2nd in Command of The Golden Fleet
---
>[!infobox]
> 
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> Type | Stat |
>  :----: | --- |
> Type  | NPC |
> Pronouns | `=this.pronouns` |
> Occupation | `=this.role` |
> Associated Groups | `=this.faction`
> Race | `=this.race` |
> Age | `=this.age` |
> Languages | Common | 
> Nationality | `=this.Nation` | 
> Residence | `=this.town` | 
> ###### Status
> Type | Stat |
> :----: | --- |
> Status  | `=this.status` |
> ##### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
Astra is the second in command of [[The Golden Fleet]], residing in the golden palace found at the centre of the fort. She seems to be sole owner of a mysterious power that allows her to "see through everything" and even lets her see into the future somewhat, showcased when [[Halfbie]]  through a butter knife at her with her back turned to test a theory and she dodge it with no issues. 

### Description
#### Appearance
Astra is described a good looking [[human]] with bright, piecing golden eyes (the source of her mysterious ability). She is typci9ally seen wearing black.

#### Personality
Externally, she is incredibly charismatic being bale to win over a lot of [[the party]] almost instantaneously after just a short conversation. Most likely through a combination of her abilities and her station, she has become almost bored of life and what it has to offer. Towards the end of her first meeting [^1] with [[the party]], [[Halfbie]] asks if she would be willing to join them in the [[Organisation of Free Cities (OFC)|OFC]], She declined the offer citing that she already had everything she could ever want and more at the fort and that she was confident that they would be unable to destroy the fort. 

Despite knowing [[the party]]'s intentions, she still allowed [[the party]] to at least attempt destroying the fort without her hindrance nor her help. She treated the raid as entertainment rather than an actual threat  because from her vantage-point the future where [[the party]] failed to take over the fort is all but written in stone. 

Despite this, she is still genuinely interested in seeing how [[the party]] perform. this is best shown when she appears behind [[Mordecai Reverence|Mordecai]] in the mess hall [^2] to gloat about her [[Mordecai Reverence|Mordecai]] had been unsuccessful in convincing any of the guards or workers to sabotage the fort's defences. 

### Relationships
#### [[Halfbie]] 
She seems to somewhat respect [[halfbie]], after they were the only one to resist her charms as well having the boldness to ask her to defect from the fort. 

#### [[The Party]]
She seems to have a form of morbid curiosity towards [[The Party]], however in the end she doesn't seem to care either way about them 

#### The Fort 
The majority of [[The Golden Fleet]] seem to be very aware of her abilities to see through everything and everyone. This has leads to many of them to be very cautious of the commander and some even going as far as to hate her as from their perspective, she seems to very uptight and uncaring about them and the fort.

### Trivia
- The reason astra allowed [[the party]] to go ahead with their plan is because [[Sam Gallon]] rolled a Nat 20 on a persuasion check for her join the [[Organisation of Free Cities (OFC)|OFC]]. [[James Absolom]] resolved this by having her remain neutral as in his words: 'there is no way she would abandon [[The Golden Fleet]]'.


### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```

[^1]: [[Session 56]]

[^2]: [[Session 57]]
