The macros in this module might require some configuration depending on how you have set up your game. Below is listed a walkthrough of setting up every macro.

***

# D66
The D66 macro is fairly simple. Chat in FoundryVTT supports HTML formatting, and this macro consists only of simple HTML. To make it look like the example below, you need to use the [Custom CSS module](https://foundryvtt.com/packages/custom-css/) with the [CSS snippets found here](https://github.com/iAmbrosius/fbl-macros/wiki/Visual-Improvements#custom-css).
![A d66 roll](https://github.com/iAmbrosius/fbl-macros/blob/master/wikiassets/d66.png)

# Dice Roller
The dice roller is fairly easily configurable to either be a GM roller or customized to roll commonly rolled skills or similar for characters.

The dice roller is an easy script. It will display a dialogue like the one appearing when you click a skill. A name, and default values can be set in the script for ease of use: `CONFIG.rollDialog.prepareRollDialog("NAME OF ROLL", BASE DICE, SKILL DICE, GEAR DICE, "ARTIFACT" (e.g. `"d12"`), MODIFIER, DAMAGE, CONFIG.diceRoller);`

Important to note that the NAME OF ROLL and ARTIFACT are strings, which means you need to put the content within "" (e.g. `"Survival Roll"`).

Here's an example of a Pride dice roll script:
`CONFIG.rollDialog.prepareRollDialog("Pride", 0, 0, 0, "d12", 0, 0, CONFIG.diceRoller);`

# Push Roll
Pretty self-explanatory. This macro pushes the previous roll. There is no configuration necessary for this one.

# Conditions
This macro fetches Journal Entries that have the exact name of the various conditions, and presents a chat message with links to the various Journal Entries.

Again, this is an HTML macro and not a script. To configure it to work with your setup you either want to change the names within the brackets `@JournalEntry[CHANGETHISHERE]`. Or you can name the various journal entries similar to this one: `Cold`

The conditions presented by the macro are as follows:

* Cold
* Hungry
* Sleepy
* Thirsty

# Find a Prey
This macro has been made with the help of [this FVTT macro video](https://www.youtube.com/watch?v=GEv5lzd5JJU). It is a bit more advanced, but of note is that it rolls on a table called "Find a Prey". I suggest creating a rolltable with the same exact name, instead of changing the macro. 

# Journeying Mishaps
Similar to the above macro, this one also depends on rolltables. These rolltables can be found in the [Forbidden Lands Party Sheet module](https://foundryvtt.com/packages/forbidden-lands-party-sheet/). I advice importing these rolltables to your world and NOT changing the names.

# Magic Mishaps
Another one using the same base as the above macros. Magic Mishaps rolls on a rolltable name... You guessed it `Magic Mishaps`. Make a table with that name for this macro to work.

# Critical Injuries
This macro takes the above base script even further. In addition to rolling on tables named like so:
* Critical Injuries - Blunt Wounds
* Critical Injuries - Slash Wounds
* Critical Injuries - Stab Wounds

If you intend to use your own table names you need to find a code snippet like this: `printInjury(game.tables.entities.find(t => t.name === "Critical Injuries - Stab Wounds").roll().results[0]` And change the name within "".

In addition! Because the Forbidden Lands system supports Critical Injuries as individual items, the macro fetches the item entity as a draggable unit, and posts the chat card of the item. For this to work you need to have a rolltable that consists of item entities and not text. To only use text you need to replace this part `@${result.collection}[${result.resultId}` with this `${result.text}`. You can find the part to replace within the blue text under `let chatData = {content: INSIDE HERE}`. You also need to remove `card: game.items.get(result.resultId).sendToChat(),` found right below the part you just edited.

# Mental Horror
Note! The rolltable is in this macro named: `Horror Trauma`. This macro functions almost exactly the same as the one above. If your rolltable only contains text results you need to do the same edit as you did in the Critical Injuries macro.

# Init: Deal to Player & Reset and Shuffle
These macros are dependent on the [Card Support (Unofficial) module](https://foundryvtt.com/packages/cardsupport/). They assume that you have a "Deck subfolder" in your jounal tab named `Initiative`. If you do not, delete and re-import your initiative cards, and make sure to name the deck Initiative.

# Weather Macros
The weather macros named `Crows`, `Fog`, `Topdown Rain`, and `Snow` are dependent on the [FXMaster Module](https://foundryvtt.com/packages/fxmaster/). Install the module and click the macros when on your map scene.


