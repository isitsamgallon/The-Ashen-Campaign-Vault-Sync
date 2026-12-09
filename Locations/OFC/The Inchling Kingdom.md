---
tags:
  - Discovered
Nation: OFC
dg-publish: true
city type: Large Town
icon: place
discovery: Discovered
---

### Overview
The Inchling Kingdom is a tiny kingdom found in the forests near [[Twopines Estate]], [[Organisation of Free Cities (OFC)]] and home to the [[Inchlings]]. The kingdom was building a large mushroom patch in a clearing, each mushroom being converted into a house for the residents. The kingdom is notably [communistic](https://en.wikipedia.org/wiki/Communism#:~:text=A%20communist%20society%20would%20entail,the%20means%20to%20this%20end.) , and its closest person to a leader is an inchling called [[Dill Billington]].

### Notable Residents
```dataview
TABLE WITHOUT ID
  file.link AS "Name", status as "Status"
From "Named Characters & Beasts"
Where town = "Inchling Village"
```

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```