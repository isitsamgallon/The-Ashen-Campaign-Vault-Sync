---
dg-publish: true
Nation: The Forts
icon: place
aliases:
  - Emerald Fort
---
> [!infobox]
> 
>  # `=this.file.name`
> ![[@TheEmraldFort_New.jpg]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  HQ | HQ |
>  Alignment | Neutral |
>  Founder | Unknown |
>  Current Leader | [[Kaes]] |
>  Previous Leader | [[Genevieve †]] |
>  ##### Key Members
>  ```dataview
>  table gender as "Gender", age as "Age",  race as "Race"
>  WHERE contains( faction, this.file.name)
>  ```

### Overview
A mercenary fort that used to be led by [[Genevieve †]] and is the rival to [[The Tulan Fort]]. It is located far east of [[The Dawn Empire]] and is the closest point to [[Lost Haven]] by sea. It is described as a sprawling city of people with many of them acting as standing soldiers for their leader, [[Genevieve †]], whose family have run the fort for 1000s of years. With [[Genevieve †]] herself running it for at least 200 years. It notably sided with the [[Organisation of Free Cities (OFC)|OFC]] during [[The War for the OFC's Freedom]] and was a part of [[The Coalition]] during [[The Sundering]].

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```