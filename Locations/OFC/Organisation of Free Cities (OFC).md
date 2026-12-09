---
aliases:
  - OFC
dg-publish: true
tags:
  - Discovered
icon: place
Nation: OFC
city type:
discovery: Discovered
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@OFC_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | [[Human]] |
>  Founder | [[Caden SteelBreaker †]] & Other Lords |
>  Current Leader | [[The Party]] |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  FROM "Locations" and !"Locations/OFC/OFC" and !"Locations/OFC/Organisation of Free Cities (OFC)"
>  WHERE Nation = "OFC" 
>  
>  ```

### Overview
The OFC is an offshoot nation of The Dawn Empire, created after one of the wars between the empire and Ehobel. It was initially run by corrupt nobles and an ex-Dawn Empire General,  [[Caden SteelBreaker †]]. After [[The War for the OFC's Freedom]], the OFC is now under the leadership of [[The Party]], which has [[OFC Plans|instigated many reforms]], including removing the previous leadership. 

### Society
#### Economy
Before the party's reforms, the nation used the [[Money#Credits|credit]] system, which took the form of purple tattoos on people's arms, displaying the amount of money (Or debt) someone had. Money could then be transferred between parties via a magical spell. 

#### Attitudes 
Many of the inhabitants of the OFC were known to be quite racist, especially towards Elves. However, this has since changed when [[Steve Ulan]] Mistook the party's wish for the world to stop being so racist and started forcibly making people stop being racist with imprisonment and torture. 

##### Magic
Magic in the OFC was highly restricted. Anyone who wanted to use magic had to get a magic license, or they would be arrested. The party has since lifted this restriction.

#### Diplomatic & Trade Relations
##### Ehobel
The OFC has strong relations with the Ehobel due to their friendship with its Empress, [[Obeus Yelris]], who promised to come to the party/ OFC's aid if needed.

##### The Dawn Empire
Initially, the OFC had terrible relations with the Dawn as they were not only responsible for a lot of the people's bloodshed due to the various wars fought on the land, but the Emperor was also insistent on reclaiming what he saw as rightfully his. 

##### The Emerald Fort
The Fort and the OFC have a good relationship due to the deal the Party struck with [[Genevieve †|Genevieve]], which resulted in the fort providing much of the nation's protection and armies during the war. 

##### Fort Moldan
[[Fort Moldan]] and the OFC have a terrible relationship because the [[Dwarves]] infiltrate [[The Black Tower]] and rob the nation of all its gold. The Party are currently trying to retrieve it.  

### Geography 
The OFC is mainly made up of dense forests and tall spruce trees. The nation is slightly bigger than the [[Uvam Dynasty]] and is surrounded by water on all sides but one, which borders with The Dawn. 

[[Chenris Tallfellow ‡]] and [[The Party]] made great use of the OFC's geography during [[The War for the OFC's Freedom]]. They used the dense woods for ambushes. Because it was surrounded by water on most sides and had only one entrance by land, they used that entrance as a natural choke point to control their enemy's movements.  

### History
#### Wars Between Ehobel and The Dawn Empire
Due to the OFC's position between [[Ehobel]] and the Dawn Empire, it was often used as a battleground for their wars. After one particularly bad skirmish, the Dawn retreated out of modern-day OFC and left it to ruin. This led to some of the army, and presumably Caden, defecting and forming the OFC. 

##### The Ethertwist Haunter
[[The Ethertwist Haunter]] was created during one of these wars, most likely the [[4th Dawn vs Ehobel War]]. The creation story showed that the parents of the baby, who would inevitably become the herald, travelled to the land now known as OFC when the Emperor told them it would be a safe place to move to and start a family.

During one of the illusions in [[The Black Woods]]], the party witnessed one of the Elven attacks when searching for [[The Pages]].

### Notable NPCs
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "OFC" 

```

### Static Map
![[OFC_Map.jpg]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```