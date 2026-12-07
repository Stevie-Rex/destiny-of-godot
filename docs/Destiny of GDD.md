# Game Idea Document

## Destiny of

![Destiny of title art](images/image5.jpg)

A game idea by Steve O'Shea

---

## Game Identity

The identity of the game is that the player will go out on various adventures in the world of Lufaria. It will be one interconnecting plot, similar to the Trails series, where each game is linked to the next game.

## Key Ideas / Aims for the Game

- To give the player a sense of adventure.
- Allow players to experience an interconnecting story.
- References back to old turn-based games, such as older Final Fantasy titles and other older RPGs.
- Has a sort of rest and feel, but also takes references from Japanese games.
- Starts basic but then goes into a lot of technical aspects.
- An internal plot about the destiny of Lufaria being manipulated, and the higher-ups in the religion are trying to make sure that the destiny of the world does not change, hence the name *Destiny of*.

## Genre / Story Summary

### Genre

The genre of the game is going to be a turn-based RPG where players explore in a 2D and/or a 3D space, depending on how I feel about each of them. Players are able to explore a vast world, but each area, each game, or each group of games will focus on one particular continent within that world.

### Mechanics

The main mechanic of the game will be the turn-based battle system. In this turn-based battle system, one idea potentially could be that each character has their own unique mechanic, where they each have their own special resource or something. They use that resource to access their unique mechanic, along with standard HP and MP. Obviously, this needs to be thought about.

Because of magic casters, another option would be to have a general temper gauge, almost, that can be used in slots of 1 to 3 to allow each character to use their own separate ability. Would need to think about whether this bar would be shared across the entire party or each character would have their own bar.

### Features

The main feature for the game is going to be turn-based battles, but another key feature I want to focus on is character development, similar to the Star Ocean games or the Tales games. When you're in a particular town or a particular city, village, or just generally along the journey, I want to implement little character interactions between each of the characters. This is to maybe experience how each of these characters can relate to each other, but also just learn a bit more generally about what the character is and what their identities are.

Another key feature I want to implement in the game as well is a lot of customization with the battle system. I like the idea of being able to adapt your party to the way that you want the party to play. One thing I particularly want to do with this game is to explore ways that the player themselves can customize different party members. This could be for a job system or some sort of system where you can essentially build each character the way you want. Obviously, have a general path where maybe a character is better as a magic job or a character is better as a physical job. Outside of that, they're able to essentially develop each character within the game in any sort of way that they want.

## Art Style

### Example Ideas for Art Style

![Art style reference 1](images/image3.png)

![Art style reference 2](images/image9.png)

![Art style reference 3](images/image7.png)

![Art style reference 4](images/image8.png)

### Art Style Ideas

The aim of the art style is to be similar to the Hilda style for things like concept art, character portraits, and that kind of thing, because that's the style that I find easiest to draw and also get the best ideas out of. The freebie models are going to be based on Tales of Vesperia if I go with 3D models. If I go for a style that's a bit more 2D-based, I might go for a pixel art style. That's something I want to potentially explore before I start researching ideas.

## Ideas for Characters

### Main Concepts

The main concept for this game regarding characters will be that all the characters are interlinked together, and each character is an important part of the world (similar to the way that the Trails games follow their characters). This is something I want to explore. I definitely want to introduce some sort of maid character that maybe has some important role regarding the discovery of magic around the world. Again, this is something I want to explore further in the future before I start 100% implementing these ideas.

### Character 1: Healer Character

**Name idea:** Penny

#### Description of Character

One of the main ideas I've got for this particular character is that she is going to be a young, geeky character that wears glasses. She's going to have medium brown hair that goes to around shoulder height. She wears a cardigan, shorts, and leggings, and boots as well.

She's going to be a healer/scholar character. She's partly inspired by the Scholar class from Final Fantasy XIV, but I want it to be different. One of the key differences that will be noticed straight away compared to the Scholar class in Final Fantasy XIV is that she won't have control of a fairy. I was thinking that she would use some form of nature magic to shield party members and provide other healing abilities as well.

She's going to be learning in a school, and then I need to develop the ideas. Either because she wants to start exploring the outside world or because of some sort of event relating to this character, she ultimately decides to join the party and go on the adventure with them. This is a connection that I'll need to make at some point in the future.

Penny is going to have green hair, somewhat short, down to her shoulders. She's going to wear glasses. For clothes, she's going to wear a greenish cardigan with a button shirt underneath it. She generally wears the cardigan open and keeps it just around her shoulders. She's going to wear black shorts with leggings. Finally, she's going to wear black boots, and she's going to have some freckles around her face to give her that sort of geeky look.

> **Note:** The original document gave Penny both medium brown hair and green hair. Pick one.

#### Moodboard / Ideas

![Penny moodboard 1](images/image4.jpg)

![Penny moodboard 2](images/image1.jpg)

### Ideas for Main Characters

For the two main characters I want the female character to be a sort of maid, and I kind of want magic to be a newly discovered thing in this world. In the first set of games magic is the main focus, as it's a new discovery for the region and people are trying to work it out and that sort of thing. This person is mysterious and kind of already has magic under control.

Whereas the second main character is more of a physical adventurer, and he's just doing his own business, going on his adventures and that sort of thing. He's easygoing. I want a mix of Zidane but also take it a little bit more seriously. I don't want to tone it down too much because I like that sort of style of male character, but I think I want him to be fun and free-going. He's serious when the time's right and he knows when he needs to ultimately protect people and that sort of thing.

## Story Ideas

This section will be used in the future to write up story ideas and to write the general plot for the game.

## Technical Details

### Engine of Choice

The final game is going to be using the **Godot engine** (currently Godot 4.7). I've decided on Godot for the game for a few reasons:

- It is free and open source, with no licensing fees or runtime fees to worry about.
- It is lightweight and quick to iterate in, which suits a solo project.
- It has a dedicated 2D engine, so pixel art, tilemaps and sprites work in pixel coordinates directly instead of being a 3D engine pointed at a flat plane. This is a big advantage for a pixel art RPG.
- GDScript is easy to pick up, and it gives me a quick way to build the menus, dialogue and battle logic that an RPG relies on.
- Its 3D support is capable enough for a stylised, low-poly RPG if I do decide to go the 3D route.

### If I Go the 3D Modelling Route (Might Be Likely)

If I go the 3D route, I would need to look into understanding and learning 3D modelling, particularly things like character development and creating models. That's something I'm going to need to explore and learn in my spare time. It's very easily possible. It's just that I need to spend the time learning the concept and see which tool might potentially be easier. Godot imports models in glTF format, so whichever modelling tool I choose needs to export to that.

### If I Go 2D ("Seems Easier With My Disability")

If I go the 2D route, which looks to be the easier route because of my disability, then it might be a good idea to look into Aseprite and guide myself on how to learn pixel art over the next few weeks (before I start developing some art stuff for the game). Aseprite exports PNG sprite sheets that Godot can import directly.

## Pixel Art Style Ideas

![Pixel art reference 1](images/image2.png)

![Pixel art reference 2](images/image6.png)

![Pixel art reference 3](images/image10.png)

The style I'm going for with this game is a pixel art style, but I'm going to have the main portraits for the game be drawn by hand by me. Then I'm going to convert the characters into a pixel art style.

I kind of want to go for an anime aesthetic, but at the same time I want to try and make it my own unique sort of style. I do want to make the character designs kind of modern when I can, because I kind of want it to be in a semi-modern setting and that sort of thing. It really depends on the area that the game's in, because some areas I want to be more advanced with technology compared to other areas. That's something else I want to consider when I'm designing the game.

All the environments that the player walks around in during the game will be in the pixel art style. Like I said, it will only be menus and the characters themselves that are drawn by hand.

I kind of want to also look into how Trails did their sprites for Trails in the Sky and Trails to Azure, to maybe possibly go towards more of that sort of style as well (because of the Trails inspiration). At the same time I think pixel art might ultimately be the way to go because it's the easiest kind of thing to go for design-wise.

![Pixel art reference 4](images/image11.png)

![Pixel art reference 5](images/image12.png)

### Pixel Art Scale

Tiles are 32×32 pixels. In Godot, 2D units are pixels, so one tile is simply 32 pixels and no pixels-per-unit import setting is needed. Characters use 32×32 frames, and their collision sits at the feet.

The game renders at a 640×360 base viewport and scales up by whole numbers (×3 at 1080p, ×6 at 4K). In Godot this means setting the base window size to 640×360, using a stretch mode that keeps pixels sharp (`viewport`, or `canvas_items`) with integer scaling, and setting the default texture filter to **Nearest** so sprites don't blur.

Pipoya's free tileset is stand-in art for prototyping only and will be replaced before release.

## Mechanics

As for the battle design that I'm still thinking about, I'm kind of undecided between having some sort of class system in place or having a standard level-up system. I do want some form of customizability where this character's better at spells, or this character's better at physical, or this character's better at defence, but you can kind of flex it a little bit in some sort of way. I kind of want to implement some sort of way to change how the turn system works to make sure that it's unique in some sort of way and it's not just a standard turn-based system.

### Turn-Based Battles

For the turn-based battle system, I am considering ways to combine different mechanics to create something unique.

#### Turn Stacking & Defend System

I am thinking about a defensive mechanic where skipping an action to defend stores an extra turn for the character's next turn, similar to the system in Bravely Default. Characters can stack up to a maximum of two turns at once.

#### Action Costs (Full Turns vs. Half Turns)

Abilities and attacks could have varying turn costs:

- **Half-turn actions:** Weaker attacks or minor abilities use half a turn.
- **Full-turn actions:** Standard or stronger attacks consume a full turn.

If a character stores two turns by defending, they could perform several combinations on their next move:

- Up to four half-turn actions.
- Two full-turn actions.
- A mix, such as one full-turn action and up to two half-turn actions.

#### High-Cost Abilities & Limit Breaks

Additionally, powerful abilities, such as high-level spells or limit breaks, could require two stored turns to activate, allowing players to unleash massive actions by spending both turns simultaneously.

#### Turn Size Mechanic

During the game there will be a main mechanic where characters will start with one turn in size at the beginning of a round.

An example of how this turn-based battle system might work is for Penny, the scholar character that I'm designing:

- Her weaker abilities, such as her basic heal and her basic attacks, will be half a turn.
- The stronger abilities, like her shields and things that actually protect the character fully, will be a full turn.
- Her limit break and any other abilities that I might think up will be two whole turns.
