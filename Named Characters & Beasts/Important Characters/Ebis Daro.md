---
tags:
  - NPC
  - Important
Nation: Unknown/Unclear
type: important
Status: Alive
dg-publish: true
town: Unknown/Unclear
age: Adult
race: Unknown
gender: Male
icon: vip
faction:
  - Unknown
aliases:
  - Ebis
role: BBEG
pronouns: Unknown
---
> [!infobox]
> #  `=this.file.name`
> ![[Ebis Daro Portrait.png]]
> ###### General Information
> | Type | Stat |
> | :----: | --- |
> | Type  | NPC |
> | Pronouns | `=this.pronouns` |
> | Occupation | `=this.role` |
> | Associated Groups | `=this.faction` |
> | Race | `=this.race` |
> | Age | `=this.age` |
> | Languages | Common | 
> | Nationality | `=this.Nation` | 
> | Residence | `=this.town` | 
> ###### Status
> | Type | Stat |
> | :----: | --- |
> | Status  | `=this.status` |
> ##### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  [[Session 15]] |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |


### Overview
Ebis Daro is a mysterious and immensely powerful antagonist encountered within the Ashen Campaign setting. A master shapeshifter and a figure of considerable magical might, he is suspected of being affiliated with [[Ignatius]] and [[the Ashen Cult]], and may be connected to the legend of [[The Unbroken Coin - A Tale of Two Brothers]]. He commands legions of [[Ash Spawn]] and deploys magical constructs known as Aspects to carry out his will.

### Description
Ebis Daro is a being of profound magical ability, capable of shape-shifting into numerous forms and [[races]]. He wields the [[Firesoul Greatsword]], an ornate blade that ignites upon drawing, and has demonstrated the power to convert fallen soldiers into [[Ash Spawn]], forcibly extract and corrupt psychopomps, and detect scrying attempts from vast distances

He is known to deploy Aspects magical copies of himself that function as proxies. These constructs can shapeshift when damaged and, while formidable, do not harm Ebis himself upon their destruction. Ebis appears to draw strength from [[the party]]'s victories, as their defeat of his Aspect only seemed to fuel his army.

#### Personality
Ebis Daro is characterised by immense arrogance and a cruel, dismissive demeanour. He regards others with contempt, referring to [[Viktor Malkovich|Viktor]] as a "tick" with "no bearing on the schemes of the lion above it". He delights in displays of power, such as effortlessly transforming an entire battlefield of the fallen into his own soldiers, and takes what he wants without negotiation, "I take what I want".

Despite his brutality, he is not without a certain calculated pragmatism; he spared [[Viktor Malkovich|Viktor]]'s life, deeming him unworthy of the effort to kill, and used him as a messenger to spread fear. [[Seifer Willow ‡|Seifer]], who fought alongside him during [[the Sundering]], described him as "weird" and "always a creep".

#### Appearance
When encountered directly during the Battle of [[Blackwall]], Ebis Daro appeared as a figure enveloped in a burgundy red mantle with fine gold detailing that covered his body from head to toe. His face was obscured by a simple gold mask. He carried the [[Firesoul Greatsword]], which burst into flames upon being drawn. He was accompanied by a young girl wearing a similar gold mask.

His presence exuded an overwhelming aura of power; [[Viktor Malkovich|Viktor]], upon beholding him, felt an instinctive urge to kneel.

### Notable Information
- Shapeshifting: Ebis Daro is a prolific shapeshifter. Known forms he has taken include the leader of [[the Red Cult]], a dwarf Grandmaster teaching [[Obeus Yelris|Obeus]] Yelris, a tall elven man, and even [[Claribelle Reverence †]]
- Identity and Origins: He was once a student at [[Strixhaven]]. He is suspected of working with [[Ignatius]] and the Ashen Cul. Legend Lore cast on his name yielded the cryptic response that "no one called Ebis Daro" exists, suggesting the name may be an alias.
- Aspects: Ebis creates magical Aspects of himself to hunt his enemies. These constructs can shapeshift and are formidable opponents, but killing them does not harm Ebis himself.
- [[The Sundering]]: [[Seifer Willow ‡|Seifer]] revealed that she and Ebis fought on the same side as commanders during [[the Sundering]], though she found him deeply unpleasant
- Ebis Daro was first encountered by [[the party]] in the [[Wooden Hearth Inn]] in [[Ishnmel]] during [[Session 15]], where he introduced himself as the Grandmaster of the [[Mage's Guild]].
- In [[Session 32]], [[Haldir Heleyarus|Haldir]] Heleyarus detected and extracted an [[Aspect of Ebis Daro]] from within [[Obeus Yelris|Obeus]] Yelris.
- During [[Session 48]], [[the party]] learned that Ebis had been impersonating someone, and [[Viktor Malkovich|Viktor]]'s casting of _Legend Lore_ on his name produced no definitive results.
- In [[Session 65]], [[Viktor Malkovich|Viktor]] attempted to scry on Ebis using a book [[Chenris Tallfellow ‡|Chenris]] had provided as an anchor. Ebis detected the attempt and returned a piercing glare that [[Viktor Malkovich|Viktor]] felt in his bones. Shortly thereafter, an [[Aspect of Ebis Daro]] marched on [[Blackwall]].
- [[Session 66]] saw [[the party]] engage and defeat the Aspect in a brutal battle. However, their victory was short-lived. Ebis Daro himself appeared on the battlefield, converting the fallen soldiers into hundreds of new [[Ash Spawn]]. He then forcibly extracted the psychopomp from [[Viktor Malkovich|Viktor]]'s cloak and corrupted it into an ash-and-lava servant. Ebis spared [[Viktor Malkovich|Viktor]], dismissing him as insignificant, and departed through a portal. [[The party]] was left reeling, confronted with the horrifying question of how to defeat an enemy who turns every defeat into fuel for his army

### Known Forms Taken
- The leader of [[The Red Cult]]
- The person that exploded themselves outside the airship in the [[Organisation of Free Cities (OFC)|OFC]].
- Grandmaster Ebis (As a Dwarf teaching [[Obeus Yelris]])
- Grandmaster Ebis 
- [[Claribelle Reverence †]]
- Tall Elvin Man

### History & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```