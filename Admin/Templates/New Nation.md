---
dg-publish: false
---
> [!infobox]
> 
> # `=this.file.name`
> ![[ImagePlaceholder.png|cover hsmall]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race |  |
>  Founder |  |
>  Current Leader |  |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  From "Locations"
>  WHERE contains( Nation, this.file.name)
>  ```

#INFORMATION_MISSING_OR_OUT-OF-DATE 
### Overview


### Geography


### Known Locations


### Static Map


### ### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```
