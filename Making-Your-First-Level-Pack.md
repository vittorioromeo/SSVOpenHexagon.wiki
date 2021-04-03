This document will guide you through the process of making and uploading a level to the Steam Workshop.

## Table of Contents
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Content Structure](#content-structure)
*   [Creating your First Custom Level](#creating-your-first-custom-level)
*   [Uploading to the Steam Workshop](#uploading-to-the-steam-workshop)

## Getting Started

### Prerequisites

Open Hexagon uses [**Lua**](http://www.lua.org/) as the main scripting language for custom levels, alongside [**JSON**](https://www.json.org/json-en.html) for level metadata and configuration files.

It is recommended to be somewhat familiar with both languages before diving into Open Hexagon content creation, but if you're feeling brave and have previous programming experience you can just try to "wing it" by modifying existing levels and learning on the fly. A quick and fun way of learning the syntax of the above languages is the "Learn X in Y minutes" website:

- [Learn X in Y minutes: Lua](https://learnxinyminutes.com/docs/lua/)

- [Learn X in Y minutes: JSON](https://learnxinyminutes.com/docs/json/)

Check out the [Lua Reference](https://github.com/SuperV1234/SSVOpenHexagon/wiki/Lua-Reference) page for all the Lua functions you can use in the game. In addition, check out the [JSON Reference](https://github.com/SuperV1234/SSVOpenHexagon/wiki/JSON-Reference) page to know all of the attributes for the different types of JSONs in the game.

### Content Structure

Open Hexagon custom content is organized in the following hierarchy:

- **Level Pack** *(folder)*
  - **`pack.json`** *(main JSON metadata file)*
  - **Levels** *(folder containing level JSON metadata files)*
    - **`mylevel.json`**
  - **Music** *(folder containing music `.ogg` and JSON metadata files)*
    - **`mysong.ogg`**
    - **`mysong.json`**
  - **Scripts** *(folder containing `.lua` scripts)*
    - **`mylevel.lua`**
  - **Styles** *(folder containing visual style JSON metadata files)*
    - **`mystyle.json`**

Therefore, the main unit of work that can be published and installed is a **pack**. Inside a pack, you can have an arbitrary number of **levels**, **musics**, **scripts**, and **styles**. A completed level requires a [level `.json` metadata file](https://github.com/SuperV1234/SSVOpenHexagon/wiki/JSON-Reference#levels), **music `.ogg` file**, [music `.json` metadata file](https://github.com/SuperV1234/SSVOpenHexagon/wiki/JSON-Reference#music), **level `.lua` script**, and a [style `.json` file](https://github.com/SuperV1234/SSVOpenHexagon/wiki/JSON-Reference#styles). All the separate files are linked together by [linking attributes](https://github.com/SuperV1234/SSVOpenHexagon/wiki/JSON-Reference#linking-attributes), specified in the level `.json` metadata files.

## Creating your First Custom Level

The easiest way to get started is to subscribe to the ["Example Workshop Level
"](https://steamcommunity.com/sharedfiles/filedetails/?id=2157745755) on the Steam Workshop, navigate to its contents (usually `C:/Program Files (x86)/Steam/steamapps/workshop/content/1358090/2157745755`), and copy-paste that folder into your `Open Hexagon/Packs/` folder<a href="#note1" id="note1ref"><sup>1</sup></a>.

After that, rename the pasted `2157745755` to something else (e.g. `MyFirstPack`), and start exploring its contents with your favorite text editor (personally, I use [Visual Studio Code](https://code.visualstudio.com/)).

Delete the `Example Workshop Level.workshop.json` file (as it will be generated automatically when you upload your pack to the workshop), and the preview image `.png` file, as you will provide one yourself later.

Start by taking a look at `pack.json` - there are multiple fields to change. Note that Open Hexagon expects every single level pack to have a unique id - therefore, to minimize the chance of collisions between packs made by different authors, you should specify a sufficiently unique `"disambiguator"` that is very unlikely someone else might accidentally use. Such field will not be displayed in game, so it can be completely arbitrary. You should fill out the rest of the pack JSON with the information you like. All available attributes for the pack JSON can be found [here](https://github.com/SuperV1234/SSVOpenHexagon/wiki/JSON-Reference#packs).

After that, you should explore the other folders and see how things work. The `.json` and `.lua` files are commented, so you should have enough context to figure out how things are linked together and what role they play.

The level logic is stored in `Scripts/Levels/examplelevel.lua`. Please refer to the [Lua Reference](https://github.com/SuperV1234/SSVOpenHexagon/wiki/Lua-Reference) to figure out what the used functions do, and to discover new functions to play around with. You will notice a bunch of `u_execScript` and `u_execDependencyScript` calls at the top of the Lua file - these are other scripts that the level script depends on. Dependencies should always be provided as part of your pack folder<a href="#note2" id="note2ref"><sup>2</sup></a>.

Now it's up to you! Explore the dependencies, experiment with the code, add your own music<a href="#note3" id="note3ref"><sup>3</sup></a>, and - when you're satisfied - share your pack on the workshop and ask for feedback from other players, in order to perfect it. Keep in mind that you can join our official Discord before or during level development to ask for help and share your ideas - see [Where to get Help](#where-to-get-help) for more information.

## Uploading to the Steam Workshop

The current recommended way of uploading your level to the Steam Workshop is to use the provided `OHWorkshopUploader.exe` command-line tool available in your Open Hexagon folder<a href="#note4" id="note4ref"><sup>4</sup></a>.

When running the tool, you'll see a few options:

```text
Enter one of the following options:
0. Create a new workshop item.
1. Upload contents of an existing workshop item.
2. Set preview image of an existing workshop item.
3. Exit
```

If you intend to upload a brand new level, then write `0` and press *enter*. On success, the program will give you back a workshop item id:

```text
Successfully created new workshop item: 2165863494.
```

Copy that id to your clipboard as you're going to need it for later. Once you have finished creating and testing your custom level, you should have a folder under `Packs/` containing all its data. To upload it, write `1` and press *enter*. You will be prompted to enter the workshop item id you want to upload data to - you should now paste the id you previously copied<a href="#note5" id="note5ref"><sup>5</sup></a>.

You will then be prompted to enter the path to the folder containing the data. Please insert an absolute path to the pack folder (e.g. `C:/MySteamLibrary/common/Open Hexagon/Packs/MyFirstPack`) and keep following the instructions on screen. Your data should now be uploaded to the workshop.

Finally, you can write `2` and press *enter* to add a preview image to your workshop item. A 620x620 `.png` image is recommended for this task - you will need to provide an absolute path to the image similarly to what you have done in the previous step.

***

1: If you are not sure where Open Hexagon is installed, you can navigate to the folder by right-clicking on Open Hexagon in your Steam library, selecting "Properties", going to the "Local Files" tab, and then clicking on the "Browse Local Files" button.<a id="note1" href="#note1ref">↩︎</a>

2: It is possible that in the future I will implement a solution to share dependencies between different packs, but that is not available yet and it is not a priority. For now, think of a level pack as a standalone self-contained entity.<a id="note2" href="#note2ref">↩︎</a>

3: Please ensure that the music files you upload to the Steam Workshop are not protected by copyright laws. If they are, you should get explicit permission from the copyright owner for them to be used as a custom Open Hexagon level, and always credit the original artists as part of your workshop item description.<a id="note3" href="#note3ref">↩︎</a>

4: If you are not sure where Open Hexagon is installed, you can navigate to the folder by right-clicking on Open Hexagon in your Steam library, selecting "Properties", going to the "Local Files" tab, and then clicking on the "Browse Local Files" button.<a id="note4" href="#note4ref">↩︎</a>

5: Or any existing id for a workshop item you own, if you intend to update it rather than creating a new one. If you need to get the ID for an existing pack you want to update, you can always extract it from the URL by visiting your pack on the Steam Workshop and taking the digits at the end of the URL.<a id="note5" href="#note5ref">↩︎</a>