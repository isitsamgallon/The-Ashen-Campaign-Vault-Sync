---
dg-publish: true
Nation: Ehobel
icon: place
discovery: Discovered
---
> [!infobox]
> 
> # `=this.file.name`
> ![[@Ehobel_new.jpg]]]
> ###### Basic Information
> 
>  Type | Info |
> :----: | --- |
>  Primary Race | [[Elves]]|
>  Previous Leader | [[Ashira Yelris †]] |
>  Current Leader | [[Obeus Yelris]] |
>  ##### Cities & Towns 
>  ```dataview
>  table discovery as "Discovery Status"
>  From "Locations" and !"Locations/Ehobel/Ehobel"
>  WHERE contains( Nation, this.file.name)
>  ```


### Overview
The home nation of the [[Elves]], it is currently led by the Empress, [[Obeus Yelris]]. [[Obeus Yelris|Obeus]] came into the role after her mother[[Ashira Yelris †]] died. 

### Society
#### The Nation's Capital
[[Ishnmel]] is the capital city of Ehobel. It was previously [[Renabel]], but it was moved sometime after [[The Sundering]] when [[The Tower of Ishnmel]] was constructed. 

#### Attitudes
Many of the [[Elves]] are known for having superiority complexes. They often look down on other species, seeing them as a mix of unclean, poor, Inferior, or short-lived. 

They often use slavery to make their lives easier, so they don't have to do any hard work. Many of their towns and cities are built like beach resorts or have many amenities that would usually be reserved for the ultra-wealthy of other nations. 

#### Diplomatic & Trade Relations
Ehobel and [[The Dawn Empire]] have a significantly strained relationship because they are constantly at war. The exact reasons for these wars are unknown, but [[The Party]] theorises that they could be caused by [[The Dawn Empire]]'s Emperor, [[Galen Verix ‡]], having once been in love with the previous empress, Ashira Yelris.

Ehobel trades heavily with the [[Uvam Dynasty]]. The two nations are connected by the [[Goldpass Bridge]], making [[Nas Anor]] and [[Yokotori]] large trading towns. 

Due to [[The Party]] being good friends with Obeus, relations between the [[Organisation of Free Cities (OFC)|OFC]] are excellent, with her promising to help the OFC if they ever needed it. 

### History
#### The Sundering
Ehobel was one of the major groups that participated in the Sundering as a member of  [[The Coalition]], supplying foot soldiers, mages, and scholars. 

#### The Towers
After the Sundering, [[Niaross †]] flew to Ehobel and helped construct [[Other Information/The Towers|the tower]] of [[Ishnmel]]. [[Ishnmel]] was then built around [[Other Information/The Towers|the tower]] to protect it from [[The Ashen Cult]] and similar groups. It was then made the capital shortly after. 

#### Wars with The Dawn Empire
At least four wars have occurred between the two empires, with the [[4th Dawn vs Ehobel War]] taking place as little as weeks before the start of the campaign. These wars also led to the creation of the [[Organisation of Free Cities (OFC)|OFC]] due to The Dawn's unwillingness to defend that land after one of the wars. 

### Notable
```dataview
TABLE town as "Home Town", Status as "Status"
FROM #NPC
WHERE Nation = "Ehobel" 

```
### Static Map
![[Ehobel_Map.jpg]]

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```