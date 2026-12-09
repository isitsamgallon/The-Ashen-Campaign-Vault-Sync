---
tags:
  - NPC
  - Important
Nation: Uvam Dynasty
town: Yokotori
dg-publish: true
aliases:
  - Robert
  - Mr Thornwood
race: Tiefling
age: Adult
gender: Male
Status: Dead
icon: npc
role:
pronouns:
---
>[!infobox]
> 
> #  `=this.file.name`
>![[IMG_3613.jpeg]]
> ###### General Information
> Type | Stat |
>  :----: | --- |
>  Type  | NPC |
>  Pronouns | He/ Him |
> Occupation | Leader of the [[Organisation of Free Cities (OFC)]]'s military & cultural exchange with [[Uvam Dynasty]] (Formerly), Leader of the [[Fruit Cutters]] (Formerly) |
>  Race | [[Human]] |
> Age | 40/50s |
>  Languages | Common | 
>  Nationality | [[Uvam Dynasty]] | 
>  Residence | [[Organisation of Free Cities (OFC)|OFC]] | 
>  Family | [[Claribelle Reverence †]] (Wife), [[Mordecai Reverence]] (Child), [[Theodore Thornewood]] (Son), Unnamed Siblings |
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | `=this.Status` |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Scene |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
Robert is [[Mordecai Reverence|Mordecai]]'s biological father and was the main reason [[Mordecai Reverence|Mordecai]] was unable and fearful about returning to the [[Uvam Dynasty]]. Since his defeat in [[Session 36]], he has taken up residence in the OFC after being kicked out of the [[Fruit Cutters]].

### Description
#### Appearance
Robert is an average-sized [[human]] covered in battle scars. He is missing many of his limbs, including a leg, an arm and some fingers. All of which have been replaced by prosthetics.

#### Personality
Robert has a cold and cruel personality, especially towards his son, [[Mordecai Reverence|Mordecai]]. He enjoys war and being unkind to those around him that he sees as weak, or even worse, weak-willed. He can be incredibly spiteful and prideful, often to his own detriment.

Having worked in the military, or because of his Spiteful personality, he is incredibly strict, especially around how people address him. he does not care for people calling him Robert or any other nickname and insists that people refer to him at minimum as Mr Thornwood.

##### Mordecai
Before [[Mordecai Reverence|Mordecai]]'s magic randomly activated, he seemed to be fine with [[Mordecai Reverence|Mordecai]], if a little disappointed that [[Mordecai Reverence|Mordecai]] didn't take to the blade as well as their siblings had. However, after the incident, Robert blamed [[Mordecai Reverence|Mordecai]] for actively killing his wife and youngest children. He never attempted to find out what actually happened. he ruthlessly hunted [[Mordecai Reverence|Mordecai]] out of Uvam and set up specific patrols to make sure [[Mordecai Reverence|Mordecai]] could never return without being killed or in fear.

Immediately after his defeat, he was bitter and spiteful that his child had not only beaten him unfairly, but also kept him alive. He desired to die a warrior's death and saw [[Mordecai Reverence|Mordecai]]'s mercy as not only weak but disrespectful of how way of life.

Now that he lives in the [[Organisation of Free Cities (OFC)|OFC]], he is the leader of the military force and takes great pleasure in mocking and annoying [[Mordecai Reverence|Mordecai]]. His favourite way to try to convince [[Mordecai Reverence|Mordecai]] that they aren't much better than him

##### The Party
Robert doesn't have many strong opinions about [[the Party]]'s members, except that he loathes being under their command rather than the other way around.

- He seems to have great respect for [[Wurinn Fuuldrusch|Drache]] and for people who served in the military.
- He seems to be ok with [[Halfbie]], mainly because they seem to respect him, calling him Mr Thornwood at all times (even without being asked). Halfbe also doesn't seem to shy away from being called a 'butcher' or 'murder' like the other members of their Party, which is a quality he admires in himself and his people.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
