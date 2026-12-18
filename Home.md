>[!IMPORTANT]
> Not all the Wiki pages are up-to-date. Check which ones are accurate on the tracker before

# Overview
**Nexus Forge** is a modular toolset designed to create and handle the creation and processing of data (dialogues, characters, items, etc.) through easy-to-use interfaces and remain UI-agnostic in-game by making use of built-in and custom signals.

## Dialogues
* Create dialogues with a graph-based easy-to-use visual interface.
* Create complex dialogues with a large range of nodes, such as choices, random & conditional paths and complex events that set variables (Blackboard), call methods and emit signals.
* Create dynamic text by making use of the custom parser. Select random strings out of a group, get a variable and display it as a string or call a method to obtain it. There are many possibilities.
* Use context-aware strings that changed based on available data.
* Create localized dialogues and preview it using the built-in previewer or provide your own
* Set up live-preview of your dialogue for the localization window.

## Global Data
* Manage globally-accessible data via the Blackboard.
* Structured in a folder-like system.

This module is also used to format strings on other modules.

## Characters
* Create detailed character sheets
* Character sheets can contain basic data such as a name and gender, or complex data such as a species, stats, skills, traits and custom data.
* Depending on settings, you'll be able to access your characters directly, no need to register them first in the singleton.

## Species
* Create species and subspecies with unique names, descriptions and custom stats.
* Create unique species using the hybridization system
* Using the genetic inheritance system, your species can obtain the stats of their ancestors perfectly or partially.


## Stats/Skills/Traits
* Define basic data for your stats, skills and traits
* Customise them further by adding custom data to each.


## Items
* Create items and basic and nested item categories.
* Set basic and custom data to each item. Flags are supported too.
* Define the value of each item.

## Currencies
* Create custom currencies and assign them each a value to create a multi-currency economy (DnD inspired).
* Quickly calculate currencies and do operations using provided methods and objects.

## Recipes
* Create crafting recipes for your items. Set custom data of each recipe too.
* Make the recipes as simple or as complex as needed, each ingredient supporting custom data.

## Quests
* Create complex quests containing stages and objectives.
* Let the plugin keep track of (Log) which quests have been done and if they were successful.
* Let the quest manager progress the quest automatically for you.
* Custom events for when a quest is successful or failed. As well as branching based on the result.

## Context-Formatting Strings
* Context-aware strings that change based on data available to it.

---

# Access and Documentation

All modules can be accessed via the **`NexusForge`** autoload singleton (`NFPluginGameHandler` class).

The plugin is fully documented. Enabling the use of the offline documentation (**F1**) within the editor to search for technical documentation for almost all custom classes and resources provided.

---

# Update Tracker
In here shows all the wiki pages that are up to date. Note that in-engine documentation IS up to date.

- [x] Configuration
- [x] 01. Dialog Tool: Discourse
- [x] 02. Variables tool: Blackboard
- [ ] 03. Characters tool: Persona
- [ ] 04. Species tool: Kindred
- [ ] 05. Skills & Traits tool: Talents
- [ ] 06. Items & Currency tools: Depot
- [ ] 07. Recipes tool: Blueprints
- [ ] 08. Quest tool: Odyssey
- [ ] 09. Argument-Formatted Strings: Phrase Maps
- [ ] 10. Custom Stats
- [ ] 11. Tools and Utilities
- [x] A. Defining Character Attributes