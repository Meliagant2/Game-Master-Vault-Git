---
publish: true
title: 🦸‍♀️5e - Rogue
description: A master of stealth and subterfuge, reliant on trickery, keen reflexes, and quick fingers to gain the upper hand.
created: 2026-07-20T12:11:02.585+02:00
modified: 2026-12-17T11:34:22.008+01:00
published: 2026-12-17T11:34:22.008+01:00
tags:
  - "#Classes"
  - "#5e"
socialImage: "[[98. Diverses/Bilder/Regelwerk Bilder/Regelwerk Klasse Rogue 5e.png]]"
dateitags:
  - "#Classes"
  - "#5e"
image: "[[98. Diverses/Bilder/Regelwerk Bilder/Regelwerk Klasse Rogue 5e.png]]"
status: ⏳
classtype: Martial
---

> [!metadata]- Metadata
>
> > [!metadataoption]- Status
> >
> > #### Status
> >
> > | | |
> > |---|---|
> > |**Status** | `INPUT[Status][:status]` |
> > |**Publish**|`INPUT[inlineSelect(option(true), option(false)):publish]`|
>
> > [!metadataoption]- Bild
> >
> > #### Bild
> >
> > | | |
> > |---|---|
> > |**Bild 1**|`INPUT[imageSuggester(optionQuery("")):image]`|
>
> > [!metadataoption]- Info
> >
> > #### Info
> >
> > | | |
> > |---|---|
> > |**Display Title** | `INPUT[textArea:title]`|
> > |**Kurzbeschreibung** | `INPUT[textArea:description]`|
> > |**Class Type**|`INPUT[inlineSelect(option(Full Caster), option(Half Caster), option(Martial)):classtype]`|

Go back to [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 02. Classes/5e - 02. Classes|5e - 02. Classes]].

# 🦸‍♀️5e - Rogue🦸‍♀️

> [!bildrechts]
> ![[98. Diverses/Bilder/Regelwerk Bilder/Regelwerk Klasse Rogue 5e.png|Regelwerk Klasse Rogue 5e.png]]

Rogues rely on cunning, stealth, and their foes' vulnerabilities to get the upper hand in any situation. They have a knack for finding the solution to just about any problem. A few even learn magical tricks to supplement their other abilities. Many Rogues focus on stealth and deception, while others refine skills that help them in a dungeon environment, such as climbing, finding and disarming traps, and opening locks.

In combat, Rogues prioritize subtle strikes over brute strength. They would rather make one precise strike than wear an opponent down with a barrage of blows.

Some Rogues began their careers as criminals, while others used their cunning to fight crime. Whatever a Rogue's relation to the law, no common criminal or officer of the law can match the subtle brilliance of the greatest Rogues.

## Class Table

| Level | PB  |    HP    | Hit Die | Ability Increase | Sneak Attack | Features                                        |
| :---: | :-: | :------: | :-----: | :--------------: | :----------- | :---------------------------------------------- |
|  1st  | +2  | 8 + CON  |  +1d8   |                  | 1d6          | Roguish Expertise, Cunning Action, Sneak Attack |
|  2nd  | +2  | +5 + CON |  +1d8   |                  | 1d6          | Class Feat, General Feat, Skill Feat            |
|  3rd  | +2  | +5 + CON |  +1d8   |                  | 2d6          | Archetype                                       |
|  4th  | +2  | +5 + CON |  +1d8   |   +1 (max +4)    | 2d6          | Class Feat, General Feat, Skill Feat            |
|  5th  | +3  | +5 + CON |  +1d8   |                  | 3d6          | Combat Tactics, Reliable Talent                 |
|  6th  | +3  | +5 + CON |  +1d8   |                  | 3d6          | Class Feat, General Feat, Skill Feat            |
|  7th  | +3  | +5 + CON |  +1d8   |                  | 4d6          | Archetype Feature                               |
|  8th  | +3  | +5 + CON |  +1d8   |   +1 (max +5)    | 4d6          | Class Feat, General Feat, Skill Feat            |
|  9th  | +4  | +5 + CON |  +1d8   |                  | 5d6          | Evasion                                         |
| 10th  | +4  | +5 + CON |  +1d8   |                  | 5d6          | Class Feat, General Feat, Skill Feat            |
| 11th  | +4  | +5 + CON |  +1d8   |                  | 6d6          | Archetype Feature                               |
| 12th  | +4  | +5 + CON |  +1d8   |   +1 (max +5)    | 6d6          | Class Feat, General Feat, Skill Feat            |
| 13th  | +5  | +5 + CON |  +1d8   |                  | 7d6          | Cunning Celerity                                |
| 14th  | +5  | +5 + CON |  +1d8   |                  | 7d6          | Class Feat, General Feat, Skill Feat            |
| 15th  | +5  | +5 + CON |  +1d8   |                  | 8d8          | Archetype Feature                               |
| 16th  | +5  | +5 + CON |  +1d8   |   +1 (max +5)    | 8d8          | Class Feat, General Feat, Skill Feat            |
| 17th  | +6  | +5 + CON |  +1d8   |                  | 9d6          | Elusive                                               |
| 18th  | +6  | +5 + CON |  +1d8   |                  | 9d6          | Class Feat, General Feat, Skill Feat            |
| 19th  | +6  | +5 + CON |  +1d8   |                  | 10d6         | Archetype Feature                               |
| 20th  | +6  | +5 + CON |  +1d8   |   +1 (max +6)    | 10d6         | Grand Larcenist, Epic Boon, Class Feat, General Feat, Skill Feat |

## Core Class Traits

> [!charakterklasse]+ Starting Proficiencies
> |                                |                                                                                                              |
> | ------------------------------ | ------------------------------------------------------------------------------------------------------------ |
> | **Armor Training**             | Light Armor, Light Shields                                                                                   |
> | **Weapon Proficiencies**       | Simple, Martial                                                                                              |
> | **Saving Throw Proficiencies** | <u>Choose one proficiency of each A and B:</u> **(A)** Dexterity OR Wisdom; **(B)** Intelligence OR Charisma |
> | **Skill Proficiencies**        | <u>Choose any 5 Skills</u>                                                                                   |
> | **Tool Proficiencies**         | Disguise Kit, Poisoner's Kit, Thieves' Tools                                                                 |
> | **Starting Equipment**         | <u>Choose A or B</u>: **(A)** ; **(B)** 150 SP                                                               |

### Martial Class

**<u>Maneuver Ability:</u>** Strength or Dexterity (Whichever is higher)
**<u>Maneuver Attack:</u>** `STR/DEX + Proficiency Bonus`
**<u>Maneuver Save DC:</u>** `8 + STR/DEX + Proficiency Bonus`
**<u>Combat Traditions:</u>** You gain proficiency in two of the following Combat Traditions: [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Combat Maneuvers/5e - Combat Traditions/5e - Tradition of Attentiveness/5e - Tradition of Attentiveness|🤺Attentiveness]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Combat Maneuvers/5e - Combat Traditions/5e - Tradition of Comradery/5e - Tradition of Comradery|🤺Comradery]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Combat Maneuvers/5e - Combat Traditions/5e - Tradition of Cunning/5e - Tradition of Cunning|🤺Cunning]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Combat Maneuvers/5e - Combat Traditions/5e - Tradition of Swiftness/5e - Tradition of Swiftness|🤺Swiftness]]
**<u>Exertion:</u>** The <u>Martial Table</u> shows how much [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Combat Maneuvers/5e - Maneuver Rules/5e - Exertion|🤺Exertion]] you have to use Manuevers. To use one of these Maneuvers, you must expend an amount of Exertion as defined by the Maneuver. You regain any spent [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Combat Maneuvers/5e - Maneuver Rules/5e - Exertion|🤺Exertion]] at the end of a **Short** or **Long Rest**.
**<u>Maneuvers:</u>** You know a number of Maneuvers from Combat Traditions you are proficient in as shown in the <u>Martial Table</u>. The <u>Maneuvers Known column</u> of the <u>Martial table</u> shows when you learn more maneuvers from a tradition you are proficient with, while the <u>Maneuver Degree column</u> shows the highest degree you can select maneuvers from at a given level. Whenever you gain a level in this Class you can replace one of your Maneuvers with another Maneuver of your choice.
**<u>Fighting Style:</u>** You gain one Fighting Style [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]] of your choice.
**<u>Weapon Masteries:</u>** You can use the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Equipment/5e - Weapons/5e - Weapon Mastery Properties/5e - Weapon Mastery Properties|🗡️Mastery]] Properties of all Weapons you are proficient in.
**<u>Extra Attack:</u>** Starting at <u>5th Level</u>, you can attack twice, instead of once, whenever you take the Attack action on your turn. Starting at <u>11th Level</u> you can attack three times and starting at <u>17th level</u> you can attack four times. This is shown in the Martial table below.

#### Martial Table

> [!charakterklasse]+ Martial Table
> | Level | Exertion | Maneuvers Known | Maneuver Degree | Attacks per Attack Action |
> | :---: | :------: | :-------------: | :-------------: | :-----------------------: |
> |  1st  |    3     |        2        |       1st       |             1             |
> |  2nd  |    3     |        3        |       1st       |             1             |
> |  3rd  |    5     |        4        |       1st       |             1             |
> |  4th  |    6     |        5        |       1st       |             1             |
> |  5th  |    8     |        6        |       2nd       |             2             |
> |  6th  |    9     |        7        |       2nd       |             2             |
> |  7th  |    11    |        8        |       2nd       |             2             |
> |  8th  |    12    |        9        |       2nd       |             2             |
> |  9th  |    13    |       10        |       3rd       |             2             |
> | 10th  |    14    |       10        |       3rd       |             2             |
> | 11th  |    15    |       11        |       3rd       |             3             |
> | 12th  |    16    |       11        |       3rd       |             3             |
> | 13th  |    17    |       12        |       4th       |             3             |
> | 14th  |    17    |       12        |       4th       |             3             |
> | 15th  |    18    |       13        |       4th       |             3             |
> | 16th  |    18    |       13        |       4th       |             3             |
> | 17th  |    19    |       14        |       5th       |             4             |
> | 18th  |    19    |       14        |       5th       |             4             |
> | 19th  |    20    |       15        |       5th       |             4             |
> | 20th  |    20    |       15        |       5th       |             4             |

#### Class Maneuvers

```base
formulas:
  Tradition: link(file, title)
  titleasname: link(file, title)
properties:
  formula.titleasname:
    displayName: Name
views:
  - type: table
    name: 5e - Template; Choose Combat Tradition
    filters:
      and:
        - dateitags.containsAll("#5e", "#Combattradition")
        - classes.contains("Rogue")
        - '!dateitags.contains("#Legacy")'
    order:
      - formula.Tradition
      - description
      - classes
    sort:
      - property: file.name
        direction: ASC
    columnSize:
      formula.Tradition: 178

```

<br>

#### Fighting Style Feats

```base
formulas:
  Feat: link(file, title)
  titleasname: link(file, title)
properties:
  formula.titleasname:
    displayName: Name
views:
  - type: table
    name: 5e - Class Feats; Fighting Styles
    filters:
      and:
        - dateitags.containsAll("#5e", "#Feat")
        - '!file.name.contains("Template")'
        - category.contains("Class")
        - file.name.contains("Fighting Style")
    order:
      - formula.Feat
      - category
      - level
      - prerequisite
      - repeatable
      - ability
      - source
    sort:
      - property: level
        direction: ASC
      - property: file.name
        direction: ASC
    columnSize:
      file.name: 243
      note.level: 30
      note.prerequisite: 144
      note.repeatable: 34

```

<br>

## Class Features

### Level 1: Roguish Expertise (Flavor)

You gain the following benefits:

**<u>Languages:</u>** You have <u>three</u> **mastery levels** in [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Languages/5e - Exotic Languages/5e - Exotic Languages To Do/5e - Thieves Cant|🗣️Thieves Cant]] and you gain <u>two</u> **mastery levels** in <u>one</u> [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Languages/5e - Languages|🗣️Language]] of your choice.

**<u>No Expertise Cap:</u>** Whenever you gain [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Expertise|🎲Expertise]] in a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - Skills|💃Skill]], you can treat your [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Expertise|🎲Expertise cap]] for that [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - Skills|💃Skill]] as `5`.

**<u>Skill Expertise:</u>** You gain one level of [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Expertise|🎲Expertise]] in <u>three</u> [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - Skills|💃Skills]] that you are proficient in.

### Level 1: Cunning Action

Your quick thinking and agility allow you to move and act quickly. You gain the following benefits:

**<u>Quick Actions:</u>** On your turn, you can take one of the following actions as a **Bonus Action**: [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Actions, Bonus Actions & Reactions/5e - Actions/5e - Dash|⚔️Dash]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Actions, Bonus Actions & Reactions/5e - Actions/5e - Disengage|⚔️Disengage]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Actions, Bonus Actions & Reactions/5e - Actions/5e - Hide|⚔️Hide]], or [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Actions, Bonus Actions & Reactions/5e - Actions/5e - Utilize|⚔️Utilize]].

**<u>Steady Aim:</u>** As a **Bonus Action**, you give yourself **ADV** on your next [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack Roll]] on the current turn. You can use this feature only if you haven't moved during this turn, and after you use it, your [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Adventuring/5e - Movement/5e - Speed/5e - Speed|🏃‍♀️Speed]] is `0` until <u>the end of the current turn</u>.

### Level 1: Sneak Attack

You know how to strike subtly and exploit a foe's distraction. <u>Once per turn</u>, you can deal an extra `1d6` damage to one creature you _hit_ with an [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack Roll]] if one of the following conditions is met, as long as the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack]] uses a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Equipment/5e - Weapons/5e - Weapon Properties/5e - Finesse (Property)|🗡️Finesse]] or a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Equipment/5e - Weapons/5e - Weapon Properties/5e - Range (Property)|🗡️Ranged]] weapon:

- You have **ADV** on the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack Roll]].
- At least one of your allies is within <u>5 feet</u> of the target and the ally doesn't have the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Conditions/5e - Incapacitated|☠️Incapacitated]] condition.

The extra damage's type is the same as the weapon's type. The extra damage increases as you gain _Rogue levels_, as shown in the **Sneak Attack column** of the **Rogue Features table**.

### Level 2: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 3: Archetype (Subclass)

Choose one Archetype, which represents you best. Your Archetpye grants you new abilities at 3rd, 7th, 11th, 15th, and 19th level.

```base
formulas:
  Archetype: link(file, title)
  titleasname: link(file, title)
properties:
  formula.titleasname:
    displayName: Name
views:
  - type: table
    name: 5e - Rogue Archetypes
    filters:
      and:
        - class.containsAll(link("5e - Rogue"))
    order:
      - formula.Archetype
      - description
    columnSize:
      file.name: 243
      note.level: 30
      note.prerequisite: 144
      note.repeatable: 34

```

<br>

### Level 4: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 5: Combat Tactics

You gain the following benefits:

**<u>Blindsense:</u>** You can use your **Cunning Action** to reach out with your senses. Until <u>the end of your next turn</u> you have [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Adventuring/5e - Vision and Light/5e - Senses/5e - Blindsight|👁️Blindsight]] within a range of <u>15 feet</u>.

**<u>Cunning Strike:</u>** Whenever you make an [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack Roll]] with **ADV**, while using a **Combat Maneuver** on that [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack]], the target has **DISADV** on any [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Saves]] it makes against a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Conditions/5e - Conditions|☠️Condition]] applied by that **Maneuver**.

**<u>Improved Critical:</u>** Your [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Weapon Attack|🎲Weapon Attacks]] and [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Actions, Bonus Actions & Reactions/5e - Actions/5e - Unarmed Strike|⚔️Unarmed Strikes]] score a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Checks & Saves Outcomes/5e - Critical Success|🎲Critical Hit]] on a roll of `19 or 20` on the `d20`. If you already have a feature that increases your [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Checks & Saves Outcomes/5e - Critical Success|🎲Critical Hit]] range, you increase it by `1` instead (maximum `17-20`).

### Level 5: Reliable Talent

You gain the following benefits:

**<u>Reliable:</u>** Whenever you make an [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Ability Check/5e - Ability Check|🎲Ability Check]] that uses one of your [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - Skills|💃Skill]] or [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Equipment/5e - Tools/5e - Tools|🛠️Tool]] proficiencies, you can treat a `d20` roll of `9` or lower as a `10`.

**<u>Skill Expertise:</u>** You gain one level of [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Expertise|🎲Expertise]] in <u>three</u> [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - Skills|💃Skills]] that you are proficient in.

### Level 6: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 7: Archetype Feature

You gain the 7th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 8: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 9: Evasion

When you are subjected to an effect that allows you to make a <u>DEX Save</u> to take only _half damage_, you take _no damage_ if you _**succeed**_ on the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]], and only _half damage_ if you _**fail**_.

### Level 10: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 11: Archetype Feature

You gain the 11th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 12: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 13: Cunning Celerity

You can take two different **Bonus Actions** on your turn.

### Level 14: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 15: Archetype Feature

You gain the 15th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 16: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 17: Elusive

You gain the following benefits:

**<u>Dodge the Impossible:</u>** When you are subjected to an effect that allows you to make a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] to resist it, you have **ADV** on that [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]], as long as the triggering effect targets more than one creature.

**<u>Quick Steps:</u>** No [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack Roll]] can have **ADV** against you unless you have the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Conditions/5e - Incapacitated|☠️Incapacitated]] condition.

**<u>Saving Throw Proficiency:</u>** You gain [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Proficiency|🎲Proficiency]] in both [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 00. Ability Scores/5e - 00. Ability Scores|⚙️Abilities]] that you didn't pick at 1st level. If you are already [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Proficiency|🎲Proficient]] in one of those [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Saves]], you gain [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Proficiency|🎲Proficiency]] with another [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 00. Ability Scores/5e - 00. Ability Scores|⚙️Abilitiy]] of your choice.

### Level 18: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 19: Archetype Feature

You gain the 19th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 20: Grand Larcenist

You gain the following benefits:

**<u>Skill Mastery:</u>** You gain proficiency in all [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - Skills|💃Skills]], or <u>two</u> levels of [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Proficiency/5e - Expertise|🎲Expertise]], if you are already _proficient_.

**<u>Stroke of Luck:</u>** You have a marvelous knack for succeeding when you need to. If you _**fail**_ a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - D20 Tests|🎲D20 Test]], you can turn the roll into a `20`.

_**<u>Number of Uses:</u>**_ <u>Once</u> you've used this benefit, you can't use it again until you finish a **Short** or **Long Rest**.

### Level 20: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Epic Boon Feats/5e - Epic Boon Feats|🥇Epic Boon Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

## Inspiration/Quelle

> [!inspiration] Inspiration/Quelle
> **Class Artwork:** Aorore Folny; Player's Handbook 2024
