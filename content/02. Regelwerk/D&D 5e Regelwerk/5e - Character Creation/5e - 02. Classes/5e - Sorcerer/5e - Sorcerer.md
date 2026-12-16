---
publish: true
title: 🦸‍♀️5e - Sorcerer
description: A magic-wielder whose power springs forth from an innate element of their blood or heritage.
created: 2026-07-20T12:11:02.585+02:00
modified: 2026-12-16T10:25:53.212+01:00
published: 2026-12-16T10:25:53.212+01:00
tags:
  - "#Classes"
  - "#5e"
socialImage: "[[98. Diverses/Bilder/Regelwerk Bilder/Regelwerk Klasse Sorcerer 5e.png]]"
dateitags:
  - "#Classes"
  - "#5e"
image: "[[98. Diverses/Bilder/Regelwerk Bilder/Regelwerk Klasse Sorcerer 5e.png]]"
status: ⏳
classtype: Full Caster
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

# 🦸‍♀️5e - Sorcerer🦸‍♀️

> [!bildrechts]
> ![[98. Diverses/Bilder/Regelwerk Bilder/Regelwerk Klasse Sorcerer 5e.png|Regelwerk Klasse Sorcerer 5e.png]]

Sorcerers wield innate magic that is stamped into their being. Some Sorcerers can't name the origin of their power, while others trace it to strange events in their personal or family history. The blessing of a dragon or a dryad at a baby's birth or the strike of lightning from a clear sky might spark a Sorcerer's gift. So too might the gift of a deity, exposure to the strange magic of another plane of existence, or a glimpse into the inner workings of reality. Whatever the origin, the result is an indelible mark on the Sorcerer, a churning magic that can be passed down through generations.

Sorcerers don't learn magic; the raw, roiling power of magic is part of them. The essential art of a Sorcerer is learning to harness and channel that innate magic, allowing the Sorcerer to discover new and staggering ways to unleash their power. As Sorcerers master their innate magic, they grow more attuned to its origin, developing distinct powers that reflect its source.

Sorcerers are rare. Some family lines produce exactly one Sorcerer in every generation, but most of the time, the talents of sorcery appear as a fluke. People who have this magical power soon discover that it doesn't like to stay quiet. A Sorcerer's magic wants to be wielded.

## Class Table

| Level | PB  |    HP    | Hit Die | Ability Increase | Metamagic | Features                                                           |
| :---: | :-: | :------: | :-----: | :--------------: | :-------: | :----------------------------------------------------------------- |
|  1st  | +2  | 6 + CON  |  +1d6   |                  |     1     | Latent Power, Innate Sorcery, Sorcery                              |
|  2nd  | +2  | +4 + CON |  +1d6   |                  |     2     | Class Feat, General Feat, Skill Feat                               |
|  3rd  | +2  | +4 + CON |  +1d6   |                  |     2     | Archetype                                                          |
|  4th  | +2  | +4 + CON |  +1d6   |   +1 (max +4)    |     2     | Class Feat, General Feat, Skill Feat                               |
|  5th  | +3  | +4 + CON |  +1d6   |                  |     3     | Magical Guidance, Sorcerous Restoration                            |
|  6th  | +3  | +4 + CON |  +1d6   |                  |     3     | Class Feat, General Feat, Skill Feat                               |
|  7th  | +3  | +4 + CON |  +1d6   |                  |     3     | Archetype Feature                                                  |
|  8th  | +3  | +4 + CON |  +1d6   |   +1 (max +5)    |     3     | Class Feat, General Feat, Skill Feat                               |
|  9th  | +4  | +4 + CON |  +1d6   |                  |     4     | Sorcery Incarnate                                                  |
| 10th  | +4  | +4 + CON |  +1d6   |                  |     4     | Class Feat, General Feat, Skill Feat                               |
| 11th  | +4  | +4 + CON |  +1d6   |                  |     4     | Archetype Feature                                                  |
| 12th  | +4  | +4 + CON |  +1d6   |   +1 (max +5)    |     4     | Class Feat, General Feat, Skill Feat                               |
| 13th  | +5  | +4 + CON |  +1d6   |                  |     5     | Magical Clutch                                                     |
| 14th  | +5  | +4 + CON |  +1d6   |                  |     5     | Class Feat, General Feat, Skill Feat                               |
| 15th  | +5  | +4 + CON |  +1d6   |                  |     5     | Archetype Feature                                                  |
| 16th  | +5  | +4 + CON |  +1d6   |   +1 (max +5)    |     5     | Class Feat, General Feat, Skill Feat                               |
| 17th  | +6  | +4 + CON |  +1d6   |                  |     6     | Crown of Magic                                                     |
| 18th  | +6  | +4 + CON |  +1d6   |                  |     6     | Class Feat, General Feat, Skill Feat                               |
| 19th  | +6  | +4 + CON |  +1d6   |                  |     6     | Archetype Feature                                                  |
| 20th  | +6  | +4 + CON |  +1d6   |   +1 (max +6)    |     6     | Arcane Apotheosis, Epic Boon, Class Feat, General Feat, Skill Feat |

## Core Class Traits

> [!charakterklasse]+ Starting Proficiencies
> |                                |                             |
> | ------------------------------ |------------------------------ |
> | **Armor Training**             | None                      |
> | **Weapon Proficiencies**       | Simple Weapons                      |
> | **Spellcasting Focus Proficiencies**| <u>Two Spellcasting Focus Category of your choice</u>                   |
> | **Saving Throw Proficiencies** |<u>Choose one proficiency of each A and B:</u> **(A)** Constitution OR Wisdom; **(B)** Intelligence OR Charisma |
> | **Skill Proficiencies**        |<u>Choose 2:</u> Arcana, Deception, Endurance, Insight, Intimidation, Occultism, Persuasion, Religion, Revelry |
> | **Tool Proficiencies**         | None                      |
> | **Starting Equipment**         | <u>Choose A or B</u>: **(A)** ; **(B)** 150 SP                      |

### Spellcaster Class

#### Spellcasting

**<u>Spellcasting Ability:</u>** CHA
**<u>Spell Attack:</u>** `CHA + Proficiency Bonus`
**<u>Spell Save DC:</u>** `8 + CHA + Proficiency Bonus`
**<u>Spell List:</u>** <u>Choose one Spell Source:</u> [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Categorization/5e - Spell Sources/5e - Arcane Spell Source/5e - Arcane Spell Source|☄️Arcane Spell Source]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Categorization/5e - Spell Sources/5e - Divine Spell Source/5e - Divine Spell Source|☄️Divine Spell Source]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Categorization/5e - Spell Sources/5e - Occult Spell Source/5e - Occult Spell Source|☄️Occult Spell Source]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Categorization/5e - Spell Sources/5e - Primal Spell Source/5e - Primal Spell Source|☄️Primal Spell Source]]
**<u>Mana Points:</u>** The <u>Spellcaster Table</u> shows how many _Mana Points_ you have to cast Spells of 1st level and higher. To cast one of these spells, you must expend a number of _Mana Points_, depending on the level you want to cast the spell at, as shown in the _Mana Point table_ below. You can’t reduce your _Mana Points_ total to less than 0, and you regain all spent _Mana Points_ when you finish a **Long Rest**.

Spells of _6th level_ and higher are particularly taxing to cast. You can use _Mana Points_ to cast one spell of each level of 6th or higher. You can’t cast another spell of the same level using _Mana Points_ until you finish a **Long Rest**.

> [!charakterklasse]+ Mana Points Table
> | Spell Level | Mana Points |
> | :---------: | :---------: |
> |      1      |      2      |
> |      2      |      3      |
> |      3      |      5      |
> |      4      |      6      |
> |      5      |      7      |
> |      6      |      9      |
> |      7      |     10      |
> |      8      |     11      |
> |      9      |     13      |

**<u>Cantrips:</u>** Whenever you gain a level in this Class, you can replace one of your cantrips with another cantrip of your choice from your _Spell List_.
**<u>Spells:</u>** You prepare a number of spells from your Spell List as shown in the <u>Spellcaster Table</u>. Whenever you gain a Level in your Class, you can replace one of your prepared spells with another spell of your choice from your _Spell List_ which is no higher than your _Max Spell Level_ as indicated by the <u>Spellcaster Table</u>.
**<u>Spellcasting Focus Masteries:</u>** You can use the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Equipment/5e - Spellcasting Focus/5e - Spell Focus Mastery Properties/5e - Spell Focus Mastery Properties|🎩Spell Focus Mastery Properties]] of all [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Equipment/5e - Spellcasting Focus/5e - Spellcasting Focus|🎩Spellcasting Foci]] you are proficient in.

#### Spellcaster Table

> [!charakterklasse]+ Spellcaster Table: Full Caster (Mana Points)
> | Level | Cantrips | Spells | Mana Points | Max Spell Level |
> | :---: | :------: | :----: | :---------: | :---------: |
> |  1st  |    2     |   4    |      4      |     1st     |
> |  2nd  |    2     |   5    |      6      |     1st     |
> |  3rd  |    3     |   6    |     14      |     2nd     |
> |  4th  |    3     |   7    |     17      |     2nd     |
> |  5th  |    4     |   9    |     27      |     3rd     |
> |  6th  |    4     |   10   |     32      |     3rd     |
> |  7th  |    5     |   11   |     38      |     4th     |
> |  8th  |    5     |   12   |     44      |     4th     |
> |  9th  |    6     |   14   |     57      |     5th     |
> | 10th  |    6     |   15   |     64      |     5th     |
> | 11th  |    6     |   16   |     73      |     6th     |
> | 12th  |    6     |   17   |     73      |     6th     |
> | 13th  |    7     |   18   |     83      |     7th     |
> | 14th  |    7     |   19   |     83      |     7th     |
> | 15th  |    7     |   20   |     94      |     8th     |
> | 16th  |    7     |   21   |     94     |     8th     |
> | 17th  |    8     |   22   |     107     |     9th     |
> | 18th  |    8     |   23   |     114     |     9th     |
> | 19th  |    8     |   24   |     123     |     9th     |
> | 20th  |    8     |   25   |     133     |     9th     |

#### Spell List

```base
formulas:
  Spell: link(file, title)
  titleasname: link(file, title)
properties:
  formula.titleasname:
    displayName: Name
  note.saveart:
    displayName: Attack/Save
  note.magieschule:
    displayName: School
  note.magielevel:
    displayName: Level
  note.wirkzeit:
    displayName: Time
  note.reichweite:
    displayName: Range/Area
  note.concentration:
    displayName: Conc.
  note.effekt:
    displayName: Damage/Effect
views:
  - type: table
    name: 5e Sorcerer Spell List
    filters:
      and:
        - dateitags.containsAny("#SpelllistArcane", "#SpelllistDivine", "#SpelllistOccult", "#SpelllistPrimal")
    order:
      - formula.titleasname
      - description
    sort:
      - property: magielevel
        direction: ASC
      - property: file.name
        direction: ASC
    image: note.image
    cardSize: 150
    imageAspectRatio: 1
    imageFit: contain
    columnSize:
      file.name: 200
      note.magielevel: 56
      note.magieschule: 76
      note.wirkzeit: 55
      note.concentration: 30
      note.reichweite: 132
      note.saveart: 50

```

<br>

## Class Features

### Level 1: Latent Power (Flavor)

Your sorcerous magic is palpabel, even to those who know nothing about the arcane. You gain the following benefits:

**<u>All Eyes:</u>** As a **Bonus Action** you can spend `1` **Sorcery Point** to make your presence known. You emit a subtle pulse that causes all creatures within `60 feet` to take notice of you, allowing you to speak and be heard even in the midst of chaos. Every affected creature has **DISADV** on [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Skills/5e - WIS Skills/5e - Perception|💃Perception]] [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Ability Check/5e - Ability Check|🎲Checks]] until <u>the end of its next turn</u> and its **Passive Perception** is reduced by `5` during that time.

**<u>Magic Susceptibility:</u>** You know the [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Categorization/5e - Schools of Magic/5e - School of Divination/5e - Level 1 Divination/5e - Detect Magic (Spell)|☄️Detect Magic]] spell. You can cast it <u>once</u> without expending any _Mana Points_ and you must finish a **Long Rest** before you can do so again. If you cast the spell in this way, it doesn't require [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Concentration/5e - Concentration|🎲Concentration]].

### Level 1: Innate Sorcery

An event in your past left an indelible mark on you, infusing you with simmering magic. As a **Bonus Action**, you can unleash that magic for <u>1 minute</u>, during which you gain the following benefits:

- The [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Effects/5e - Spell Save|☄️Spell Save DC]] of your _Sorcerer spells_ increases by `1`.
- You have **ADV** on the [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Effects/5e - Spell Attack Roll|☄️Spell Attack]] of _Sorcerer spells_ you cast.

_**<u>Number of Uses:</u>**_ You can use this feature `twice`, and you regain all expended uses of it when you finish a **Long Rest**.

### Level 1: Sorcery

Your magical powers allow you to alter the magic you use in numerous ways. You gain the**Font of Magic** and the **Metamagic** benefits below.

#### Font of Magic

You can tap into the wellspring of magic within yourself. This wellspring is represented by **Sorcery Points**, which allow you to create a variety of magical effects.

**<u>Number of Sorcery Points:</u>** You have a number of **Sorcery Points** equal to `your Sorcerer level`. You can't have more **Sorcery Points** than your maximum. You regain all expended **Sorcery Points** when you finish a **Long Rest**.

You can use your **Sorcery Points** to fuel the options below, along with other features, such as **Metamagic**, that use those points.

**<u>Converting Mana Points to Sorcery Points:</u>** You can expend a multiple of `3` _Mana Points_ to gain `2` **Sorcery Points** for every 3 _Mana Points_ you expended (**no Action** required).

**<u>Creating Mana Points:</u>** As a **Bonus Action**, you can expend a number of **Sorcery Points** to gain an equal amount of _Mana Points_. Any _Mana Points_ you create with this feature vanish when you finish a **Long Rest**.

#### Metamagic

Because your magic flows from within, you can alter your spells to suit your needs. You gain the following benefits:

**<u>Metamagic Options:</u>** You gain <u>two</u> **Metamagic Options** of your choice. You use the chosen options to temporarily modify spells you cast. To use an option, you must spend the number of **Sorcery Points** that it costs.

**<u>Only one Metamagic Option per Spell:</u>** You can use only <u>one</u> **Metamagic Option** on a spell when you cast it unless otherwise noted in one of those options.

**<u>Gaining additional Metamagic Options:</u>** When you gain certain _Sorcerer levels_, you gain more **Metamagic Options** of your choice, as shown in the <u>Metamagic column</u> of the <u>Sorcerer Class table</u>. Whenever you gain a _Sorcerer level_, you can replace one of your **Metamagic Options** with one you don't know.

> [!charakterklasse]- **Metamagic options**
>
> ##### Careful Spell
>
> **Cost:** 1 Sorcery Point
> When you cast a spell that forces other creatures to make a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]], you can protect some of those creatures from the spell's full force. To do so, spend `1` **Sorcery Point** and choose a number of those creatures up to `your CHA (minimum of 1)`. A chosen creature automatically _**succeeds**_ on its [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] against the spell, and it takes _no damage_ if it would normally take _half damage_ on a successful save.
>
> ##### Distant Spell
>
> **Cost:** 1 Sorcery Point
> When you cast a spell that has a range of at least <u>5 feet</u>, you can spend `1` **Sorcery Point** to double the spell's range. Or when you cast a spell that has a range of _Touch_, you can spend `1` **Sorcery Point** to make the spell's range <u>30 feet</u>.
>
> ##### Empowered Spell
>
> **Cost:** 1 Sorcery Point
> When you roll damage for a spell, you can spend `1` **Sorcery Point** to reroll a number of the damage dice up to `your CHA (minimum of 1)`, and you must use the new rolls.
>
> You can use **Empowered Spell** even if you've already used a different **Metamagic Option** during the casting of the spell.
>
> ##### Extended Spell
>
> **Cost:** 1 Sorcery Point
> When you cast a spell that has a duration of <u>1 minute</u> or longer, you can spend `1` **Sorcery Point** to double its duration to a maximum duration of <u>24 hours</u>.
>
> If the affected spell requires [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Concentration/5e - Concentration|🎲Concentration]], you have **ADV** on any [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] you make to maintain that [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Concentration/5e - Concentration|🎲Concentration]].
>
> ##### Heightened Spell
>
> **Cost:** 2 Sorcery Points
> When you cast a spell that forces a creature to make a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]], you can spend `2` **Sorcery Points** to give one target of the spell **DISADV** on [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Saves]] against the spell.
>
> ##### Quickened Spell
>
> **Cost:** 2 Sorcery Points
> When you cast a spell that has a casting time of an **Action**, you can spend `2` **Sorcery Points** to change the casting time to a **Bonus Action** for this casting. (Rules for [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Casting Time/5e - One Spell with a Spell Slot per Turn|☄️One Spell with a Spell Slot per Turn]] still apply.)
>
> ##### Seeking Spell
>
> **Cost:** 1 Sorcery Point
> If you miss with a [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Effects/5e - Spell Attack Roll|☄️Spell Attack]], you can spend `1` **Sorcery Point** to reroll the `d20`, and you must use the new roll.
>
> You can use **Seeking Spell** even if you've already used a different **Metamagic Option** during the casting of the spell.
>
> ##### Subtle Spell
>
> **Cost:** 1 Sorcery Point
> When you cast a spell, you can spend `1` **Sorcery Point** to cast it without any [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Components/5e - Material Components|☄️Material]], [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Components/5e - Somatic Components|☄️Somatic]], or [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Components/5e - Verbal Components|☄️Verbal]] components, except [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Components/5e - Material Components|☄️Material]] components that are consumed by the spell or that have a cost specified in the spell.
>
> ##### Transmuted Spell
>
> **Cost:** 1 Sorcery Point
> When you cast a spell that deals a type of damage from the following list, you can spend `1` **Sorcery Point** to change that damage type to one of the other listed types: <u>Acid</u>, <u>Cold</u>, <u>Fire</u>, <u>Lightning</u>, <u>Poison</u>, <u>Thunder</u>.
>
> ##### Twinned Spell
>
> **Cost:** 1-9 Sorcery Points
> When you cast a spell that targets only one creature and doesn't have a range of _Self_, you can spend a number of **Sorcery Points** equal to `the spell's level` to target a second creature in range with the same spell (`1` **Sorcery Point** if the spell is a cantrip).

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
    name: 5e - Sorcerer Archetypes
    filters:
      and:
        - class.containsAll(link("5e - Sorcerer"))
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

### Level 5: Magical Guidance

You can tap into your inner wellspring of magic to try to conjure success from failure. You gain the following benefit:

**<u>Magical Guidance:</u>** When you _**fail**_ an [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Ability Check/5e - Ability Check|🎲Ability Check]], you can spend `1` **Sorcery Point** to reroll the `d20`, and you must use the new roll, potentially turning the _**failure**_ into a _**success**_.

### Level 5: Sorcerous Restoration

When you finish a **Short Rest**, you can regain expended **Sorcery Points**, but no more than a number equal to `1/2 x your Sorcerer level`.

_**<u>Number of Uses:</u>**_ <u>Once</u> you've used this benefit, you can't use it again until you finish a **Long Rest**.

### Level 6: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 7: Archetype Feature

You gain the 7th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 8: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 9: Sorcery Incarnate

You gain the following benefits:

**<u>Persistent Sorcery:</u>** If you have no uses of **Innate Sorcery** left, you can use it if you spend `2` **Sorcery Points** when you take the **Bonus Action** to activate it.

**<u>Sorcerous Spell Manipultaion:</u>** While your **Innate Sorcery** feature is active, you can use up to `two` of your **Metamagic** options on each spell you cast.

### Level 10: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 11: Archetype Feature

You gain the 11th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 12: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 13: Magical Clutch

You can reclaim some fraction of the energies you expend as you cast.

Whenever you cast a spell of level 3 or higher, you regain **Sorcery Points** equal to `1/3 x the expended Mana Points`.

### Level 14: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 15: Archetype Feature

You gain the 15th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 16: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 17: Crown of Magic

When you use **Innate Sorcery**, you can alter it and infuse yourself with the essence of magic, gaining the following benefits while this use of **Innate Sorcery** is active.

_**<u>Number of Uses:</u>**_ <u>Once</u> you've used this benefit, you can't use it again until you finish a **Long Rest** unless you spend `5` **Sorcery Points** (**no Action** required) to restore your use of it.

**<u>Burning Life Force:</u>** <u>Once per turn</u> when you are _hit_ by an [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Attack Roll/5e - Attack Roll|🎲Attack Roll]], you can expend a number of [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Hit Points/5e - Hit Dice|💖Hit Dice]], up to a maximum equal to `your CHA (minimum of one)`. Roll the expended dice, and reduce the amount of damage from that attack equal to the total rolled.

**<u>Flight:</u>** You gain a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Adventuring/5e - Movement/5e - Speed/5e - Fly Speed|🏃‍♀️Fly Speed]] of <u>60 feet</u> and can hover.

**<u>Spell Avoidance:</u>** When you're subjected to a spell or magical effect that allows you to make a [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] to take only _half damage_, you instead take _no damage_ if you _**succeed**_ on the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - D20 Tests/5e - Saving Throw/5e - Saving Throw|🎲Save]] and only _half damage_ if you _**fail**_. You can't use this benefit if you have the [[02. Regelwerk/D&D 5e Regelwerk/5e - Basic Rules/5e - Conditions/5e - Incapacitated|☠️Incapacitated]] condition.

### Level 18: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

### Level 19: Archetype Feature

You gain the 19th-level Archetype Feature of the Archetype you chose at 3rd level in this class.

### Level 20: Arcane Apotheosis

While your **Innate Sorcery** feature is active, you gain the following benefits:

**<u>Effortless Change:</u>** You can use <u>one</u> **Metamagic** option on <u>each of your turns</u> without spending **Sorcery Points** on it.

**<u>Spell Save DC:</u>** The [[02. Regelwerk/D&D 5e Regelwerk/5e - Combat/5e - Spellcasting/5e - Spell Rules/5e - Spell Effects/5e - Spell Save|☄️Spell Save DC]] of your _Sorcerer spells_ now increases by `3` instead of `1`.

### Level 20: Feats

You gain one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Epic Boon Feats/5e - Epic Boon Feats|🥇Epic Boon Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Class Feats/5e - Class Feats|🥇Class Feat]], one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - General Feats/5e - General Feats|🥇General Feat]] and one [[02. Regelwerk/D&D 5e Regelwerk/5e - Character Creation/5e - 03. Feats/5e - Skill Feats/5e - Skill Feats|🥇Skill Feat]] for which you qualify.

## Inspiration/Quelle

> [!inspiration] Inspiration/Quelle
> **Class Artwork:** Evyn Fong; Class Artwork Sorcerer D\&D5e 2024 Player's Handbook
