---
dg-publish: true
tags: Groups
icon: group
"update ": 
---
### Overview
The adventurers guild is a guild where the members can find and accept quests as well as sleeping in any adventurers guild throughout [[The Amber Realms]]. They can be found in most major cities and towns regardless of the nation's political and social leanings 

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```

