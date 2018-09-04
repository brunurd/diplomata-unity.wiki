## Overall concept  
Diplomata is a Unity plugin inspired by [Twine](http://twinery.org/), like [Fungus](http://fungusgames.com/) and [Yarn](https://github.com/InfiniteAmmoInc/Yarn), but **is not node based**.  

[[images/messages.PNG]]

The main idea behind Diplomata is to be spreadsheet-like and character-based system. The messages are cells in a order from top to bottom and left to right.  

What determine what message of the column is the right one is how you configure the conditions, for example if the first one in the the first column has the condition to be active only with a specific item and the player don't have that item the game goes to the second message of the column.  

Besides that, every column have a emitter, a character, and every column amount is part of a context, the game could be separated by contexts, for example, a context before a boss battle and a context after a boss battle.  
And been a character based system means that every context list is part of a character, because to trigger this context the player need to interact with that character.  

This is an overly brief explanation, but covering all the cited parts will be much easier to understand and to use.  

# Getting Started  

From now Diplomata is not in the Asset Store, but it is a milestone for `Diplomata 1.1`.

To start with Diplomata you can clone the repository inside your Assets folder or just import the [unitypackage](https://github.com/lavaleak/diplomata-unity/releases).

```sh
# https
git clone https://github.com/lavaleak/diplomata-unity

# ssh
git clone git@github.com:lavaleak/diplomata-unity.git
```

## Preferences

Is recommended to access the `Preferences` menu on starting with Diplomata, to setup the languages of your game. By default it's just `English`.  

[[images/preferences.PNG]]

## Characters

The first step to start to create content in the Diplomata is create a character, two characters to be clear, because the first character will be considered the player character, the protagonist.  
When a character is created in the `Characters` menu you will see the `Edit Messages` button.  

[[images/characters.PNG]]

## Contexts

On click in `Edit Messages` will be open the context list menu, here you can add a new context to the character give it a name and description and edit that context messages.  

[[images/context-list.PNG]]

On click in edit messages of the context you will see the main window of Diplomata, where you can add a column, set a emitter to the column and in the column you can add messages. On click in a message the sidebar will show extra settings of that message, where you can do things like a add a condition or tell if it message is a choice or not.  
