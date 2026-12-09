---
dg-publish: true
dg-hide-in-graph: true
discovery:
---
# Overview
Below is a lost of all locations found within the campaign. The Majority of the campaign takes place in [[The Amber Realms]].

# [[Verdant Peninsula]]
### [[Organisation of Free Cities (OFC)]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/OFC" and !#Display and !"Locations/OFC/OFC" and !"Locations/OFC/Organisation of Free Cities (OFC)"
SORT file.name
```

### [[The Dawn Empire]] or [[The Dawn Empire|The Shattered Dawn]]
```dataview
table WITHOUT ID link(file.link, aliases) as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/The Dawn Empire" and !#Display and !"Locations/The Dawn Empire/The Dawn Empire"
SORT file.name
```

### [[Uvam Dynasty]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Uvam Dynasty" and !#Display and !"Locations/Uvam Dynasty/Uvam Dynasty" and !"Locations/OFC/Organisation of Free Cities (OFC)"
SORT file.name
```

### [[Ehobel]] 
```dataview
table WITHOUT ID link(file.link, aliases) as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Ehobel" and !#Display and !"Locations/Ehobel/Ehobel"
SORT file.name
```
### [[Lost Haven]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Lost Haven" and !#Display and !"Locations/Lost Haven/Lost Haven" and !"Locations/OFC/Organisation of Free Cities (OFC)"
SORT file.name
```

### The Forts
- [[The Emerald Fort]]
- [[The Tulan Fort]]

# Other
### [[The Desert]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/The Desert" and !#Display and !"Locations/The Desert/The Desert" 
SORT file.name
```

### [[Kearlin Atoll]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Kearlin Atoll" and !#Display and !"Locations/Kearlin Atoll/Kearlin Atoll" 
SORT file.name
```

### [[The Forest of Rhen]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/The Forest of Rhen" and !#Display and !"Locations/The Forest of Rhen/The Forest of Rhen" 
SORT file.name
```

### [[The Deadlands]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/The Deadlands" and !#Display and !"Locations/The Deadlands/The Deadlands" 
SORT file.name
```
### [[The Merrihollows]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/The Merrihollows" and !#Display and !"Locations/The Merrihollows/The Merrihollows" 
SORT file.name
```

### [[Strixhaven]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Strixhaven" and !#Display and !"Locations/Strixhaven/Strixhaven" 
SORT file.name
```

### [[Luminarch Concord]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Luminarch Concord" and !#Display and !"Locations/Luminarch Concord/Luminarch Concord" 
SORT file.name
```

### [[Stilltusk]]
```dataview
table WITHOUT ID 
file.link as "§", city-type as "City Type", discovery as "Discovery Status"
from "Locations/Stilltusk" and !#Display and !"Locations/Stilltusk/Stilltusk" 
SORT file.name
```

### Standalone Locations
```dataview
list
from #Standalone
Where Nation != "Off-Continent" and Nation != "Plane of Existence"
SORT file.name
```

### [[Celestial Planes]]
```dataview
list
where Nation = "The Realm of The Gods"
SORT file.name
```

### Other Planes Of Existence
```dataview
list
where Nation = "Plane of Existence"
SORT file.name
```

### Off Continent
```dataview
list
where Nation = "Off-Continent"
SORT file.name
```
