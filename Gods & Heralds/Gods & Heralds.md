---
dg-publish: true
dg-hide-in-graph: true
aliases:
  - The Ashen Pantheon
cssclasses:
  - dvl-c
  - "!important"
  - "!important dvl-c"
---
The Ashen Gods are known across the realms. Their names are etched into the stones of ancient sanctuaries and spoken in the rituals of cities both great and forgotten. Their symbols adorn crests, tombs, and the whispered corners of everyday life. And yet- despite their reach, their presence, their undeniable weight- so few truly understand them.

The Ashen Gods are not tidy. They are not moral. They are not concerned with our categories of good and evil. Some call them tricksters, others tyrants, others still, necessary evils or forgotten truths. The more you study them, the less sure you become of who is observing whom.

### The Pantheon Members
```dataview
TABLE WITHOUT ID
cover as Image,
"**"+ file.link + "**" AS "Column Name",
	nickname AS Titles
Where race = "God" 
SORT file.name asc
```