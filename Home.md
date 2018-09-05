[[images/DIPLOMATA-Logo_CC-BY-ND_by-Bruno-Araujo.png]]

Welcome to the Diplomata documentation.  

Learn about the entities, understand the concepts and learn how to use the Diplomata to create content for you game or interactive application.  

## What is Diplomata?
  
Diplomata is a Unity multi language dialogues content management system and editor extension inspired by [Twine](http://twinery.org/), like [Fungus](http://fungusgames.com/) and [Yarn](https://github.com/InfiniteAmmoInc/Yarn), but **is not node based**.  

Diplomata manage optionally other contents of a game like characters, inventory, quests, animations and sprites.

Idealized for screenwriters, game designers, programmers and hobbyist writers, to configure and apply dialogues in any type of game.

[[images/messages.PNG]]

The main idea behind Diplomata is to be spreadsheet-like and a character-based system. The messages are cells in a order from top to bottom and left to right.  

### Messages flow

What determine what message of the column is the right one is how you configure the conditions, for example if the first one in the the first column has the condition to be active only with a specific item and the player don't have that item the game goes to the second message of the column.  

### Characters integration

Besides that, every column have a emitter, a character, and every column amount is part of a context, the game could be separated by contexts, for example, a context before a boss battle and a context after a boss battle.  

And been a character based system means that every context list is part of a character, because to trigger this context the player need to interact with that character.  

### Read More

This is an overly brief explanation, but covering all the cited parts will be much easier to understand and to use.  

# Table of contents
### Main
- [[Home]]
- [[Usage (Getting Started)|Using Diplomata plugin]]
### Diplomata Concepts
High concepts of the plugin.
- [[Spreadsheet Dialogue Tree Style|Home]]
- [[Localization|Home]]
- [[Unity Serialization Concessions|Home]]
- [[Characters attributes and influence|Home]]
- [[Characters x Interactables|Home]]
### Entities
The Diplomata entities explained.
- [[Characters|Home]]
- [[Interactables|Home]]
- [[Contexts|Home]]
- [[Columns|Home]]
- [[Messages|Home]]
- [[Conditions|Home]]
- [[Effects|Home]]
- [[Global Flags|Home]]
- [[Quests|Home]]
- [[Inventory|Home]]
### Scripting
Learn to implement the Diplomata in your application.  
- [[General|Writing Diplomata scripts]]
- [[Create a canvas|Home]]
- [[Get and set flags|Home]]
- [[Inventory management|Home]]
- [[Quests and quest log|Home]]
- [[Persistent Data (Save & Load)|Home]]
- [[Extensions|Home]]
### Contribute
How to contribute and understand the source code and documentation.  
- [[General|Contributing]]
- [[Guidelines|Home]]