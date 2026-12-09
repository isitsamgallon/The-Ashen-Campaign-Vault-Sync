---
dg-publish: true
tags: Groups
icon: group
"update ": 
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[Cover image for The Auditors.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | - |
>  Alignment | Neutral(?) |
>  Founder | [[Akin Netch ‡]] |
>  Current Leader | [[Akin Netch ‡]] (?) |
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains( faction, this.file.name)
>  ```

### Overview
The Auditors, founded by Akin Netch, are an ancient and secretive order dedicated to one sacred mission: to maintain the balance between all forces of the realm—natural and supernatural. Unlike other champions of the age, the Auditors were not bound by morality or personal allegiance. They were answerable to the realm itself, an unshakable force guided by Akin’s wisdom.

Akin saw to it that the Auditors were trained in not only martial skill but also in the subtle arts of diplomacy, espionage, and the manipulation of magic. They were sent into the world with one mandate—to audit and adjust the balance where it was necessary. Whether stopping tyrannical rulers, quelling powerful magical entities, or even tempering the ambitions of would-be heroes, the Auditors operated in the shadows, agents of equilibrium.

Each member of the Auditors has a piece of Akin, binding them to the same mission, a silent brotherhood sworn to uphold balance in all things. Their work would continue for centuries, their actions shaping the realm in ways unseen by common folk.

# Known Business Partners
- [[Galen Verix ‡]]
- [[Malachi Darkthorne †]]
- [[Astra Goldmark]]
- [[The Party]] 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```

# Trivia 
- When writing up the notes for them, [[Sam Gallon]] didn't have a name for the group since [[James Absolom]] hadn't revealed it yet. Same decided to make something up and made it super weeby. Leading to the temporary name of "The Emmence's Shadow Garden"