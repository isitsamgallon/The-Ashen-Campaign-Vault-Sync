---
dg-publish: true
tags:
  - Groups
icon: group
Nation: 
town: 
"update ": 
---
> [!infobox]
> 
> # `=this.file.name`
> ![[ImagePlaceholder.png|cover hsmall]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | HQ |
>  Alignment | Neutral Evil |
>  Founder | Unknown |
>  Current Leader | Unknown |
>  ##### Known Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains(faction, this.file.name)
>  ```

### Overview
Ivory Crest is facade for a thriving thieves' guild that operated covertly within the [[Dawnhaven]]. 

6 years ago, during a secretive initiation ceremony, [[Kal The Korrigan †]], signed the contract binding him to the guild's code and secrets. He had no choice but to continue down this unexpected path. As a member of the guild, Kal was trained in the art of thievery, lock-picking, and manipulation. Kal freed himself with the help of [[Terence Witherfeather]], Kal faked his death somehow(unknown)

The guild is also known for secretly stealing from [[Galen Verix ‡]]. They have people on the inside and there is secret access to the palace to funnel money out of the vault. 

[[Wurinn Fuuldrusch]] was forced into being a member in the [[Session 06]] [ In response to this, [[Aiden Knight]] attempted to break into the guild to steal one of the magical slips of paper.

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```