This thread is meant to provide a quick, accessible overview of how to add specific features to CDDA.  It's intended for people who want to add a thing, but don't know where to start.

# Hey, what if CDDA had a
* new way to craft an item (a [recipe!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Recipes))
* new [item!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Items)
* new [location!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Locations)
* better [NPC dialogue!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Dialogue)
* new [NPC](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-NPCs)
* new [quest!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Missions)
* new [monster!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Monsters)
* new [morale effect!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Effects)
* new [vehicle part!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Vehicle-Parts)
* new [vehicle!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Vehicles)
* new [starting profession!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-New-Professions)
* new [anything else!](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Editing-Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-Miscellaneous)

All of these can be added to the game by editing text files, because they're data files and most of CDDA's data is stored in a text file format called JSON.

## A brief intro to JSON
CDDA's data files are stored in a text format called JSON.  JSON looks complicated and intimidating when you first start, but it is just text.  You can learn to read it and understand it, and then it isn't mysterious.

True story - the author of these guides has been a professional programmer for more than 20 years. When he first started dealing with JSON a couple of years ago, he thought it was complicated, mysterious, and intimidating.  But he learned a bit about and now he can write JSON and even write guides telling other people about JSON.

### Why should you care about JSON?
JSON defines that game's data.  If you add JSON to the game that matches the game's expectations about what a bit of JSON should look like, you can add new content to the game.

You can edit JSON with a text editor, like notepad++ on Windows.  Notepad++ has a syntax highlighting mode that understands JSON, so it will help highlight possible mistakes.  On Linux, you can use any text editor that you prefer and most of them have JSON syntax modes.

### JSON Overview
CDDA's data files are stored in data/json inside the game's folder.  Each JSON file has content that looks something like this:
```
[
  {
    "id": "sig_40",
    "type": "GUN",
    "reload_noise_volume": 10,
    "name": "SIG Pro .40",
    "name_plural": "SIG Pro .40",
    "description": "Originally marketed as a lightweight and compact alternative to older SIG handguns, the Pro .40 is popular among European police forces.",
    "weight": 680,
    "volume": 2,
    "price": 75000,
    "to_hit": -2,
    "bashing": 8,
    "material": [ "steel", "plastic" ]
  }
]
```
JSON has 5 types of things in it:
* lists are collections of other things, and are enclosed in brackets like this `[ "thing", "other thing" ]`.  items in a list are separated by commas.
* objects are also collections of other things, but each item in an object consists of a key and a value, like this `"volume": 2,` .  Again, items are separated by commas, and the entire object is enclosed in braces likes this `{ "sample_object": "value" }`
* strings are words or sentences, and are always enclosed in quotes like this `"string"`.  the keys of an object are strings.
* numbers are numbers, and aren't enclosed in quotes.
* `true` and `false` are special words that are never enclosed in quotes.  they're referred to as booleans.

So the sample bit of JSON above is a list with a single object in it.  that object has several keys, some of which have string values, others have number values, and one has a list value and that list is made up of string values.

##### About file locations
All files locations referenced in these guides in the game's folder.  So if your game is in C:\Users\bob\Cataclysm\, then data/json/items/gun/50.json is at C:\Users\bob\Catacylsm\data\json\items\gun\50.json.  They use the Linux style to separate folders so if you're on Windows, you'll need to convert the guide's "/" to Windows-style "\\".

Also, although the game stores certain JSON objects in certain files or folders, it's the content of the objects that matter, not the location.  Even though 7.62mm rifles are normally defined in data/json/items/gun/762,json, you can define one in data/json/skills.json and it will still work.

## Continued in [getting started](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-Getting-Started)
Read the section on [getting started](https://github.com/CleverRaven/Cataclysm-DDA/wiki/Guide-to-adding-new-content-to-CDDA-for-first-time-modders:-Getting-Started) to learn how to make a copy of the CDDA code that you can edit.

## Mod or mainline
When you have an idea for new content, you have two options for introducing it to the game: you can either add it as an optional mod in data/mods/ , or to the mainline content in data/json .  These guides assum that you are going to add mainline content, because that's what you probably should do.

### Why not a mod?
A lot of stuff gets added to the game via mods.  Adding content through mods makes a lot of sense when dealing with a commercial, closed source, game.  But CDDA is open source, and welcomes contribution.  Content that's in a mod gets updated haphazardly at best, and sometimes mods get broken when the mainline game changes underneath them.  Content that is in mainline is much more likely to get updated when the game changes.

You should add new content to a mod if, and only if, your new content wouldn't be the kind of thing that most players would want to see.  If you want to add a new mission chain where the Old Guard rep sends you out to assassinate rival faction leaders (_please add a mission chain like this!_), that should be in mainline.  If you want to add a total overhaul of the game around an alien invasion called Cataclysm: Enemy Unknown (_please add a total overhaul of the game like this!_), that content should be in a mod.

In general, there's very few good reasons to add content via a mod and lots of reasons not to.

## Getting your content merged in mainline
The process for getting your new content merged goes like this:

1. Fork and clone the repo, develop your new content, test it.
2. Use the [web linter](http://dev.narc.ro/cataclysm/format.html) to make sure your JSON content matches CDDA's [JSON style](https://github.com/CleverRaven/Cataclysm-DDA/blob/master/doc/JSON_STYLE.md).
3. Commit your changes and push them to your repo.
4. Go to https://github.com/CleverRaven/Cataclysm-DDA/pulls and open a new pull request.  **Read the instructions in the pull request** and format your summary line correctly.
5. Wait an hour or so, and then review your pull request.  If there's a line toward the bottom that says "Some checks were not successful" then the automatic tests failed **_and your new content will not be added until the tests pass_**.  There's 3 lines below that, for "continuous-integration/travis-ci/pr", "continuous-integration/appveyor/pr", and "gorgon-ghprb" and all 3 have a "Details" link next to them.  Find the tests that is failing, click on the "Details" link, and read **_every single word and link_** on that page until you find out why your test is failing.  Then fix it and push a new set of changes.
6.  Repeat step 5 until your PR has a green check mark and a "All checks have passed" line.
7.  Wait some more.  Possibly for 3-4 days.
8.  At some point, someone who isn't a first time modder will review your PR and request that you make changes.  **_Make them._**  There's a slight chance that the reviewer is requesting a nonsense change, and if so, defend your content, but most likely they know more than you do and you should make the requested changes.
9.  Repeat steps 7 and 8 until no one is requesting any changes and at least a week has passed since you last updated.
10.  At this point - when your PR passes all tests, you've made all the requested changes, and you've waited at a week - and not sooner, if your PR hasn't been merged, then you should get on the CDDA discord and ask what needs to be done to get your PR merged.
11. At some point, your PR will be merged.  Bask in the glory of contributing to CDDA, and then get started on your next PR.

I may have made the process of submitting a PR sound difficult, but the CDDA community is friendly and welcoming to new content.  There's just a process that you need to go through, because there are a lot more people who want to add new content than there are people who can review content for inclusion.  Be patient, ask for advice, and soon you'll have a "Great contributor" tag after your name on Discourse.

I hope this guide helps.  Please PM mlangsdorf (Mark Langsdorf) on the CDDA Discord, discourse.cataclysmdda.org, or https://www.reddit.com/r/cataclysmdda/ (I'm mlangsdorf just about everywhere) if you have questions or need some help.