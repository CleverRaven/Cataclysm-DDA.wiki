Here's a list of easy jobs that don't require an extensive knowledge of the game's structure or even the ability to compile the game from sources.

TODO: Link to some github tutorial

# Terrain descriptions

Terrain and furniture have a description field, but it is only used by underbrush (check it out for an example of how it should look). Usable terrain and furniture could use describing.
For example:
* Bed is a comfortable place to sleep on
* You can't repair a broken console, it is all parts now
* Examine the window to peek through it or tear down the curtains

And so on
Files:
`data/json/terrain.json`
`data/json/furniture.json`

# NPC text snippets

NPCs are rather stiff and repetitive. They could use more varied vocabulary.

File:
`data/json/npcs/talk_tags.json`

# JSON improvements

## Add better deconstructions to terrain and furniture
Many older terrains yield very generic stuff when deconstructed.  Some things could be improved just by adding existing items to the deconstruction (the broken generator could yield a faulty engine for example).  Other things could be improved by adding new items that can then be used in more realistic crafting - for example, the refrigerator was changed to yield parts that can be used to make minifridges and minifreezers.

## Add snippet descriptions to items that have multiple types
Collectors books, as seen in [book/misc.json](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/data/json/items/book/misc.json), are an example of an item with multiple descriptions. Most books in that file should have similar multiple descriptions, and the same effect could be used to add interesting flavour to nearly any item in the game. 

## Wrapping up crafting requirements
The relatively new `requirements`/`"LIST"` syntax isn't used much and it is very useful for keeping recipes tidy and easy to update.
For example, vegetable soup lists all the vegetables. Then canned vegetable soup lists all of them again. Then jarred vegetable soup gets another copy. By wrapping it all in a requirement, we could have only one list of vegetables usable for soup, which would be cleaner and easier to manage.

A good example:
https://github.com/CleverRaven/Cataclysm-DDA/pull/20611