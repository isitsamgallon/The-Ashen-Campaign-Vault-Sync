---
dg-publish: true
dg-show-local-graph: false
dg-hide-in-graph: true
aliases:
  - The Fatebreakers
cssclasses:
  - dvl-c
  - "!important"
  - "!important dvl-c"
---
### Core Party Members
```dataview
TABLE WITHOUT ID
cover as Image,
"**"+ file.link + "**" AS "Column Name",
class AS Class,
nation AS Nation,
race AS Race
Where role = "Party Member" and Status = "Alive"
SORT file.name asc
```

### Previous Party Members
```dataview
TABLE WITHOUT ID
	cover as Image,
	"**"+ file.link + "**" AS "Column Name",
	class AS Class,
	nation AS Nation,
	race AS Race,
	type AS Type
Where role = "Party Member" and Status = "Dead"
SORT file.name asc
```
   
   
### Past Companions
```dataview
TABLE WITHOUT ID
	cover as Image,
	"**"+ file.link + "**" AS "Column Name",
	class AS Class,
	nation AS Nation,
	race AS Race
Where role = "Companion"
SORT file.name asc
```