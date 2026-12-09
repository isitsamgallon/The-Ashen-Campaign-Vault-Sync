---
tags:
  - NPC
Nation: Snowport
town: Snowport
dg-publish: true
icon: npc
Status: Alive
age: Adult
race: Human
gender: Male
faction:
  - The Hunter's Society
type: Travelling
role: Companion
class: Ranger
aliases:
pronouns:
cover: "![[ImagePlaceholder.png|300]]"
---
>[!infobox]
> 
> #  `=this.file.name`
> ![[ImagePlaceholder.png]]
> ###### General Information
> Type | Stat |
>  :----: | --- |
>  Type  | NPC |
>  Pronouns | He/ Him |
> Occupation | Hunter |
>  Race | Human |
> Age | Middle aged |
>  Languages | Common | 
>  Nationality | [[Snowport]] | 
>  Residence | [[Snowport]] | 
>  ##### Stats
> Skill | Score | Mod | Prof |
> :---: | :---: | :---: | :---: |
>  STR | 12 | +1 | <input type="checkbox" unchecked> |
>  DEX | 18 | +4 |  <input type="checkbox" checked> |
>  CON | 14 | +2 | <input type="checkbox" unchecked> |
>  INT | 11 | +0 | <input type="checkbox" unchecked>|
>  WIS | 16 | +3 | <input type="checkbox" checked> |
>  CHA | 10 | +0 | <input type="checkbox" unchecked> |
>  
>Type | Stat |
>:---: | --- |
>AC | 16 |
>Senses | Sight |
>Languages | Common |
>  
>  ###### Status
>   Type | Stat |
>  :----: | --- |
>  Status  | Alive |
> ###### Appearances
> | Type | Stat |
> | :----: | --- |
> | First Mention  |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(1)?.file.link);` |
> | Last Mention |  `$=const sessions = (dv.current().file.inlinks ?? dv.array([])).map((link) => dv.page(link)).filter((page) => page?.file.folder.startsWith('Session Notes')).sort((page) => page?.file.basename, 'asc').array(); dv.span(sessions.at(0)?.file.link);` |



### Overview
The Hunter [[The Party]] first met in [[Snowport]]. He offered to help them get to the [[Golden Fort]] safely in exchange for the 20% of the gold the party earned from the raid. There seems to be more to him than meets the eye. For example, when Halfbie was copying a spell into their spell book they made a small error and despite having only just learnt the very fundamentals of magic, he was able to point out the mistake.  

### Description
#### Personality
He is a very gruff and stern man who doesn't want to talk very often. He also doesn't like to to talk or explain himself, adding to the party's suspicions that he is more than he lets on.

### Combat Statblock
> [!statblocks|columns 4]
> 
>> [!blank]  
>> ![[ImagePlaceholder.png|right cover htiny wtiny circle lp]]
>> # Ringo
>> > Description
>> 
>> *Basics*
>> 
>> ---
| HP | AC | Initiative |
|:---:|:---:|:---:|
|78 |16 |+4 |
>>
| STR | DEX | CON | INT | WIS | CHA |  |
|:---:|:---:|:---:|:---:|:---:|:---:|:--- |
| 12 | 18 | 14 | 11| 16 | 10  |  |
| +1  | +4 | +2 | +1 | +3 | +0 | **Mod** |
|  | +7 |  |  | +6 |  | **Sav** |
>>
|  |  |
| ---:|:--- |
| **Speed** | 30 |
| **Passive Perception (WIS)** | 17 |
| **Proficiency Bonus** | +3 |
| **Darkvision** | Yes |
>> 
>> ---
>> 
>>> [!checks|no-t] 
>>> - 
>>>	- **Spell Slots**
>>>	- [ ] 
>>>	- [ ] 
>>> - **Death Saves**
>>>	- ❌
>>>	- [ ] 
>>>	- [ ] 
>>>	- [ ] 
>>>	- ✔
>>>	- [ ] 
>>>	- [ ] 
>>>	- [ ] 
>> 
> 
> 
>> [!blank]
>> ### Traits
>> **Hunter’s Tactics**
>> Once per turn, deals an extra 1d8 damage to a creature an ally has damaged this round.
>> 
>> **Favored Terrain**
>>Advantage on Survival checks to track, forage, and navigate in chosen terrain; leaves no tracks unless desired.
>>
>>**Natural Explorer**
 >>Ignores difficult terrain; cannot be surprised while conscious; advantage on initiative rolls.
 >>
 >>**Evasion**
 >>Takes no damage on a successful Dex save for half; half damage on a failed save.
 >>
 >>**Hunter’s Mark (3/day)**
 >>Bonus action to mark a creature; adds 1d6 damage to attacks; lasts 1 hour or until concentration ends.
 >>
 >> **Primeval Awareness**
 >>Can sense certain creature types within 1 mile, 3/day (no location revealed).
 >>
 >>### Actions
>>  **Multiattack**
>> Makes two attacks with bow or melee weapon.
>> 
>> **Longbow**
>> +8 to hit, range 150/600 ft., one target. Hit: 1d8+4 piercing damage (plus Hunter’s Mark if active).
>> 
>> **Shortsword**
>> +5 to hit, reach 5 ft., one target. Hit: 1d6+1 piercing damage (plus Hunter’s Mark if active).
>> 
>> **Snare Shot (Recharge 5–6)**
>> On a hit with a ranged attack, target makes a DC 15 Strength save or becomes restrained until the end of its next turn.
>
>> ### Bonus Actions
>>  **Cunning Step**
>> Can Dash or Disengage as a bonus action.
>> 
>> ### Reactions
>> **Covering Fire**
>> When an ally within 30 ft. is attacked, imposes disadvantage on the attack by firing a distracting shot.
>> 
>> ### Equipment
>> Studded leather armor, longbow (40 arrows), shortsword, hunting traps, snow cloak, arctic survival gear.

### Appearances & Mentions
```dataview
TABLE WITHOUT ID
	file.link AS "§", 
	x AS "Interactions" FROM "Session Notes"
FLATTEN x WHERE contains(x,this.file.name) 
SORT file.name DESC
```



```statblock
name: Hunter Ally
size: Medium
type: humanoid
columns: 4
subtype: —
alignment: Neutral Good
ac: 16
hp: 78 
hit_dice: 12d8+24
speed: 30 ft.
stats: [12, 18, 14, 11, 16, 10]
saves:
  - Dex: 7
  - Wis: 6
skillsaves:
  - Perception: 7
  - Stealth: 8
  - Survival: 7
  - Nature: 4
damage_vulnerabilities: ""
damage_resistances: ""
damage_immunities: ""
condition_immunities: ""
senses: "passive Perception 17"
languages: "Common plus one regional tongue"
challenge: "Ally NPC (Level 10)"
traits:
  - name: Hunter’s Tactics
    desc: "Once per turn, deals an extra 1d8 damage to a creature an ally has damaged this round."
  - name: Favored Terrain
    desc: "Advantage on Survival checks to track, forage, and navigate in chosen terrain; leaves no tracks unless desired."
  - name: Natural Explorer
    desc: "Ignores difficult terrain; cannot be surprised while conscious; advantage on initiative rolls."
  - name: Evasion
    desc: "Takes no damage on a successful Dex save for half; half damage on a failed save."
  - name: Hunter’s Mark (3/day)
    desc: "Bonus action to mark a creature; adds 1d6 damage to attacks; lasts 1 hour or until concentration ends."
  - name: Primeval Awareness
    desc: "Can sense certain creature types within 1 mile, 3/day (no location revealed)."
actions:
  - name: Multiattack
    desc: "Makes two attacks with bow or melee weapon."
  - name: Longbow
    desc: "+8 to hit, range 150/600 ft., one target. Hit: 1d8+4 piercing damage (plus Hunter’s Mark if active)."
  - name: Shortsword
    desc: "+5 to hit, reach 5 ft., one target. Hit: 1d6+1 piercing damage (plus Hunter’s Mark if active)."
  - name: Snare Shot (Recharge 5–6)
    desc: "On a hit with a ranged attack, target makes a DC 15 Strength save or becomes restrained until the end of its next turn."
bonus_actions:
  - name: Cunning Step
    desc: "Can Dash or Disengage as a bonus action."
reactions:
  - name: Covering Fire
    desc: "When an ally within 30 ft. is attacked, imposes disadvantage on the attack by firing a distracting shot."
equipment: "Studded leather armor, longbow (40 arrows), shortsword, hunting traps, snow cloak, arctic survival gear."
```
