# Newhuman.CO · Consolidation

**Minecraft Java 1.20.1** · **Forge 47.3.0** · **Java 17** · [简体中文](README.zh-CN.md)

[Download v2.0.0](https://github.com/TitusHelloworld/Newhuman-CO/releases/tag/v2.0.0) · [District guide](CONSOLIDATION.md) · [Walker controls](WALKERS.md)

**What does it take to claim a world? Give us one worker.**

Place a single worker drone and follow it. It surveys the terrain, mines stone, and builds a converter. When the first factory opens, four pioneers leave in different directions to start again. Return to the coast later and you may find a road where you used to swim.

![Worker drones flying above a Newhuman.CO factory on the coast](images/factory.jpg)

## Choose your download

Get one file from the **Assets** section of the [v2.0.0 release](https://github.com/TitusHelloworld/Newhuman-CO/releases/tag/v2.0.0).

| Download | What you get |
| --- | --- |
| `newhuman-1.20.1-2.0.0.jar` | The mod for your own world. |
| `Newhuman-2.0.0-Player-Kit.zip` | The same JAR, the world from the expansion film, an offline map of 36 sites, and bilingual guides. |

The player kit already contains the mod. GitHub’s automatic **Source code** archives only contain this documentation repository.

## Start a colony

1. Close Minecraft. Move older Newhuman JARs out of your profile’s `mods` folder. If you chose the kit, extract it first. Put one copy of the JAR in `mods`.
2. Start a fresh Creative world with commands enabled. Run `/give @s newhuman:drone_spawn_egg` and use the egg once in an open area.
3. Near the first converter, run `/newhuman workers defensive` to limit worker targeting. **By default workers may attack animals, villagers, and Survival players.** Construction, mining, and live fire permanently change terrain. Back up worlds you care about.
4. Press **J** to inspect a unit. Press **[** to open the command console, then **Tab** to switch between the squad and the factory. Check regional progress with `/newhuman consolidation`.

Prefer to explore first? Extract the kit’s `Newhuman-Consolidation.zip` so the game can find `saves/Newhuman-Consolidation/level.dat`. Open the world and keep Creative flight on. In your browser, open `Field-Map.html` and select a location to copy its teleport command. Site **01** is the founder’s factory. Site **36** is the Regional HQ.

## Three districts, one road network

Five factories establish a Zentrale. Each subsequent district begins with five new factories. Before the first regional team departs, you can choose its focus at a factory.

| Command | What to look for |
| --- | --- |
| `/newhuman focus mine` | Two supermines and a walled Neuron Nexus with three bio-processors. |
| `/newhuman focus air` | Three independent airfields housing up to nine Habicht gunships. |
| `/newhuman focus armour` | Two war factories, two Zitadell fortresses, and six pilotable walker designs. |

Workers bridge gaps, build lifts on steep routes, and mine underwater. The last road reaches the regional commander's office. You can let crews patrol the roads, take command of a squad, or pilot a vehicle yourself.

| Panther outside the War Factory | Regional HQ |
| :---: | :---: |
| ![Four-legged Panther walker with its main gun mounted above the hull](images/panther.jpg) | ![Red glass office tower with an angled roof over the sea](images/headquarters.jpg) |

## Before you play

Tested in singleplayer with Forge 47.3.0. Shaders are optional. Dedicated servers, multiplayer synchronization, and migration from older saves are unverified. Large walkers can still stop in dense woods if the crew cannot find a safe landing.

## Credits and license

I wanted to watch a civilization develop in Minecraft ever since I was a kid. I designed and playtested Newhuman.CO with development help from ChatGPT and Codex. — **Titus**

This repository contains public release information and guides. The original source code remains private. The [MIT + No Claude 1.0 notice](SOURCE-LICENSE.txt) applies only to that source code. It does not cover the compiled JAR, artwork, audio, or example world. The mod metadata says **All Rights Reserved**.

*Newhuman.CO — Armed. Armoured. Automated.*
