---
dg-publish: true
city type: Capital
Nation: The Dawn Empire
icon: place
tags:
  - Discovered
  - Tower
TS: Unknown
TQ_show_tags: true
discovery: Discovered
---
### Overview
An ancient Dwarven crypt found under the city of [[Dawnhaven]] that many regard as merely a legend. It became the home of [[The Necromantic Circle of Dawnhaven]] due to the easy access to dead bodies and the ambiguity around its existence. 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```