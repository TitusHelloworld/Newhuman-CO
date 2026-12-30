# Newhuman.CO 3.0.0 · Walker field manual

**Minecraft Java 1.20.1 · Java 17 · Forge 47.3.0–47.x**

Close Minecraft. Remove older Newhuman JARs from the profile’s `mods` folder. Install **Newhuman 3.0.0** and **Xaero’s Minimap for Forge 1.20.1, version 25.0.0 or newer** on the client. Use the same Newhuman release on the server. Xaero’s World Map and shaders are optional. English and Simplified Chinese are built in.

**Start on a copy of your world.** Construction, mining, grading, boost and live fire can permanently alter terrain. Player-fired weapons can hit allies. Give settlements and your own base plenty of clearance.

## First drive or first factory

- **Drive now.** In Creative, open the red Newhuman.CO tab and use a walker spawn egg on clear ground. The egg supplies its crew. Right-click the machine empty-handed, switch to first person or rear chase with **F5**, then steer with **WASD**.
- **Instant test drive.** In Creative, face a clear area and press **F8** to open the garage. Select a chassis and parts, then click **Deploy**. The quick row deploys the six earlier walkers and the Habicht. Every vehicle comes with crew and supplies. No research, resources, production queue or colony required. If blocked, try a larger clearing. Right-click the vehicle to take over. Rebind the garage in Controls if needed.
- **Survival.** Choose **Accept orders** and press **N** for Pip’s repairs. Use the Founder Block from the Service bay. The campaign crew starts in defensive mode. Complete four Wulf orders for industrial research and six for full command. See the [Survival field guide](Survival-EN.md).
- **Free development.** Use the Worker Drone Spawn Egg in Creative, or run `/give @s newhuman:drone_spawn_egg` with cheats. The following deployment step applies to egg-spawned workers. You need world ownership or level-2 operator permissions for command and research.

### From worker to Megafoundry

1. Release one worker on open ground near stone. Give it room to survey, quarry and build the first factory. The default worker policy can target wildlife, villagers and Survival players. At the new converter, use `/newhuman workers defensive` before switching to Survival.
2. Right-click the **Prime Block Converter** with stone, cobblestone or deepslate to deposit supplies. Empty-hand use shows status. Check `/newhuman status` or `/newhuman report` if work stalls. A paused site needs `/newhuman resume`. Release an expansion hold with `/newhuman expand`.
3. Let the pioneers expand. Before the first regional team leaves, choose `/newhuman focus armour`, `/newhuman focus mine` or `/newhuman focus air` at the first factory, or leave the choice random. Each group of five factories establishes a Zentrale. The three industrial districts connect by road to Regional HQ. Check `/newhuman consolidation`.
4. After HQ and its road, the HQ district schedules a power station and a **Megafoundry**. A healthy station turns **32 surplus stone into 128 power (P)** every two seconds, keeps 4,096 free stone after protected costs and stores 4,096 P. The final top-up only uses the stone needed, rounded up to one stone per four power. Grids are local. Use the generator panel to check it, or sneak-use to toggle it.
5. Right-click the **War Factory Console** on the **Megafoundry gallery** from within six blocks. Alternatively, open **Operations → Construction → Foundries**, select the district’s Megafoundry and choose **Design vehicle**. The ordinary War Factory builds the six classic walkers. The large hall adds the ten models below.
6. The first Megafoundry brings one **proving ground** to the network. Find its green outline in **Construction**. Up to 12 factory-built Panthers and advanced walkers can claim a bay. The patrol setting assigns up to four crewed vehicles to the six-stop circuit. Leave the south exit and centre aisle clear.

## Build beyond the regional plan

**Once Regional HQ is connected**, select any completed Zentrale in its region in **Operations → Construction → Buildings**. Choose a facility, use **Auto site** or **Near marker**, then **Queue build**. The four waiting slots can be reused. There is no lifetime quota on these projects. **Undo last** withdraws the last waiting job. Once a plot has been reserved the team finishes it, opens its gate road, then starts the next order.

To expand a mine, queue **Supermine** again. Each pit keeps its own excavation progress. The crew can return to earlier pits and use a relief quarry if the local face runs out. You can also add an Airfield in a Mining district or a Neuron Nexus in Air or Armour. Order a Generator locally before a Megafoundry. Normal materials, power and command permissions apply. The HQ itself is built once by the regional programme.

A marker is a preference within 768 horizontal blocks of that Zentrale. If it is occupied, crews search nearby, then farther afield. A long survey, a paused district, a blocked road, or an exhausted supply can delay a project. Check local status and supply before issuing another order. Before HQ opens, markers have a 384-block range, the initial district specialities still apply and a district can have at most two Supermines.

## Research and order

At a commissioned site, press **backslash** or sneak-right-click an Operations Terminal. Choose **Construction → Research**. The foundry screen also has a **Research** button. **Tab** changes branches, arrows select a project and **Enter** performs the displayed action. Activating a locked project takes you to a missing prerequisite.

- **Survival.** One active project serves the entire connected chain. The selected site pays spare stone and power once. Park a project and resume it later, even at another site on the chain. Work needs a staffed, functioning converter. Start early with **Marder-S** for 64 stone and no power. For Mammut-A, also unlock Wisent-A and the Prefabricated joints → Light plating branch. Mammut-E requires Mammut-B and Fire control II.
- **Creative.** The designer lets you try every compatible part and save drawings free. In Research, selecting a project completes it immediately once prerequisites are met. Orders still need a real hall, material, power and a clear exit. Use spawn eggs for immediate stock vehicles.
- **Designer.** Select a vehicle, chassis and fittings. Drag to rotate, scroll to zoom and right-click to reset. Check the ring limit, bay count, mass and price. Stock builds can be ordered directly. For a custom build select one of **three drawing slots per model per hall**, save, then choose **Order**. Confirm a replacement with a second click. Saved drawings can be reused. Replacing one leaves existing orders intact.

**First custom order.** Research Extra ammunition → Smoke screen. Give an otherwise stock Marder-S the Smoke screen auxiliary. Before discounts the drawing costs **896 P**. Each vehicle then costs **992 stone + 384 P** and takes **18 seconds** of uninterrupted assembly. The four-slot queue retains welding progress during power cuts. Cancelling an advanced build loses spent welding power.

**Creative shortcut.** Press **backslash → Debug**. Select the converter on the map or use the arrows. The target coordinates and current stock appear above the buttons. An active converter works even during construction. **Fill supplies** raises this base to 65,536 stone and 8,192 iron and fills each intact, linked generator to 4,096 P. These are shortcut limits. Existing surplus stays in storage. If the converter is offline, move closer or repair it. **Unlock tech → Confirm** permanently completes all 66 projects across the linked network, including any active project. Filling supplies alone leaves research unchanged.

## Ten advanced walkers

Stock figures include crew. Speed is in blocks per second. Damage is nominal **per direct hit** before armour, research, mount bonuses and exposure. Alternating guns fire one barrel at a time. The table lists stone and power per order.

| Model and role | HP | Crew | Speed | Stone / P | Primary damage and secondary action |
|---|---:|---:|---:|---:|---|
| Mammut-A · Breakthrough | 3,400 | 2 | 3.8 | 3,200 / 768 | Twin pulse 3,300 each. **G** couples both for 2 × 4,600 after charging. Eight rockets. |
| Mammut-B · Siege | 3,000 | 3 | 3.35 | 3,840 / 896 | Reinforced 380 mm siege gun, 24 rounds. HE 5,800, AP 7,200, cluster up to 1,100 in area, thermal 4,300, napalm 2,600. |
| Mammut-K · Field command | 3,200 | 3 | 3.65 | 4,096 / 1,024 | Command gun 4,200. Mark a target or rally allies. Automatic interception. Six troop seats. |
| Mammut-E · Eisenfaust | 4,800 | 3 | 3.1 | 4,480 / 1,280 | Plasma 5,200, 24 rounds. Ground slam 2,800 directly under the extended left arm. Fixed biped, ±65° traverse. |
| Wisent-A · Assault | 1,740 | 2 | 5.65 | 1,600 / 512 | Twin assault guns 260 each. Four missiles. |
| Wisent-F · Air defence | 1,520 | 2 | 5.8 | 1,792 / 640 | Four flak guns 48 each. Air-target missiles and automated interception. |
| Wisent-V · Recovery | 1,510 | 2 | 5.66 | 1,536 / 384 | Defence gun 60. Service a visible allied walker within 20 blocks. |
| Marder-S · Reconnaissance | 680 | 1 | 9.6 | 800 / 256 | Scout pulse 110. Designate visible threats. |
| Marder-J · Pursuit | 890 | 1 | 9.35 | 960 / 384 | Pursuit gun 65. One secondary command launches up to four guided rockets. |
| Marder-P · Pioneer | 960 | 1 | 7.6 | 1,024 / 384 | Twin cutters 48 each. Cut an obstacle or lay a short bridge. |

## Driver’s controls

| Default input | Action |
|---|---|
| **W / S**, **A / D**, **Space** | Drive, reverse, steer and brake. Kestrel uses Space for lift. |
| **Mouse**, **left / right click** | Aim, fire the primary, use the secondary. Wait for alignment. Front-facing third person blocks firing. |
| **V**, **G** | Optic or overhead artillery view. G selects fire mode, shell or ramp by model. |
| **Backtick** (above Tab), **Home**, **Shift** | Breach boost, return to assigned post, dismount. Space stops a boost. Steering cancels return. |
| **H** | Deploy installed smoke from direct view. It drops nearby hostile locks for roughly three seconds. Shots in flight remain dangerous. Cooldown is 12 seconds. |
| **J**, **[**, **semicolon**, **apostrophe** | Tactical feed, compact console, base status, visor overlays. Remap conflicts in Controls. |
| **Backslash** | Open the Operations map. The Creative console appears under **Debug**. |
| **I**, **R** | Teleport in powered Konzept armour. On foot, reload a personal weapon with R. |

**Ctrl** means the Sprint key throughout. If you remapped Sprint, use that key for ramps and engineering tools.

**Fire discipline.** Allow at least eight blocks for Mammut direct fire and ten for missiles. For siege fire, stop on solid ground, press **V**, pan with the mouse or movement keys and scroll to zoom. **G** cycles shells. Click to queue and allow the legs to brace. Minimum range is 22 blocks for HE, 14 for thermal or napalm and 12 for AP or cluster. The Mammut-K mortar uses HE only. Exit with **V** before using a secondary.

**Rocket trajectory.** A heavy rocket bank arcs over cover. Hold **Sprint** as you fire for a flatter shot with less flight time. Marder-P reserves Sprint and primary fire for the cutter. This key combination does not change the scout’s auxiliary rockets.

**Guns and turrets.** On a standard chassis a heavy turret adds two ring slots and slows traverse. A light open mount slews faster with less protection. Larger 128, 150 and 170 mm bores trade reload speed for power. Alternatives include rotary cannon (112), Gauss (7,600 after charging), a separate 12-rocket bank (1,250 each, left-click for a high arc or Ctrl + left-click for direct fire), an arc generator (1,250 on first contact, up to four targets) and mortar. Active defence and autoloader each cost one extra ring slot.

- **Feuersturm.** Research Rocket bank, Armoured casemate and Mammut-A to unlock this project. On Mammut-A or Mammut-K, choose Bastion or Crab, then select Feuersturm as the main gun. The heavy turret fits automatically. The battery takes seven of eight slots and brings a stock Bastion to 140 t. Switching to a different turret or incompatible chassis removes it.
- **Firing a salvo.** Press **G** to select 8 HE, 24 HE or 24 incendiary rockets. Aim at the ground 20–216 blocks away on a stock build. Left-click to lob a salvo. Under a low roof, hold **Sprint (Ctrl) + left-click** for a faster, flatter shot. You can release Ctrl after the first launch. The whole salvo follows the selected arc.
- **Cease fire.** Press **G** during a salvo to stop launching. Rockets already in flight continue. Unfired rounds stay loaded. A healthy launcher fires every 0.1 s and takes 4 s to cool down.
- **Crew tactics.** Wulf crews prefer a high arc and can switch to direct fire under cover. A single hostile draws eight HE rockets. Four contacts within 14 blocks of the aim point draw a full 24. An ally in the impact area can hold the crew’s fire. Only a pilot can select incendiaries.
- **Ammunition.** HE deals 1,250 on a direct hit. Incendiaries deal 1,100 and ignite the impact area. The 24 cells draw from a separate primary store. A deep magazine raises this to 36 rounds, supply racks to 32, both to 44. Return to a field ammunition rack to reload.
- **TPMB.** On Mammut-A, Mammut-K or Wisent-A, select **Turret → TPMB**. This integrated mount takes four slots, adds 12 t and carries twin autocannons (185 per hit) and four missiles. Left-click to fire the guns and right-click for a missile. Changing the main gun removes TPMB.
- **Prism.** Unlock Gauss rail cannon and Keil ion accelerator, then research Prism beam array. Install it under **Main gun**. Hold fire for an immediate continuous beam. Release to cut power.
- **Arc overdrive.** Combine Arc generator, Torque drive and Tracking array. Hold fire through the 0.5-second charge to sustain a discharge against up to 24 exposed targets. Damaged modules reduce coverage.
- **Gauss.** One click starts the 1.3-second charge. Keep the aim steady. The shot can pierce up to 48 breakable blocks and 12 living targets on one line, without an explosive burst.

**Blast clearance.** TNT multiples describe terrain damage strength. The last column gives the distance over which damage falls off against exposed targets. Block resistance, cover and game rules affect the result. NH structures and villages have no special blast immunity.

| Round | TNT power | Radius (blocks) |
|---|---:|---:|
| Reinforced 380 mm siege HE | 8× | 40 |
| Mortar HE | 5× | 28 |
| Demolition | 4× | 20 |
| Plasma | 4.5× | 22 |
| Rocket bank and Feuersturm HE | 2× | 13 |
| Feuersturm incendiary | 2× | 13 |
| Pod missile | 0.7× | 5.6 |
| Siege napalm | 3× | 20 |
| Mortar napalm | 2× | 15 |

**Equipment.** Composite reduces hull damage by 29%. Light plates save 9 t at the cost of 17% more damage. Sprint drive adds 18% speed before weight penalties. Torque drive improves acceleration, braking and turning. Rangefinder adds 28% range. Tracking array adds 8% and helps against moving targets. Deep magazine adds 50% to stores. Radar, flank turrets and ammunition racks use 2, 3 and 2 payload bays respectively.

**Getting over terrain.** Bastion and Ram use four legs. Crab and Hunter ride low on six. Crawler has twelve. Runner and Kestrel are for Wisent and Marder. Hold Space on Kestrel for up to four seconds of lift, at most 6.5 blocks above takeoff. Land to recharge. Keep advanced walkers out of deep water.

**Cliffs.** Research Plated suspension → Wall-climbing shoes and install **Wall winch** struts on a ground chassis. Stay at or below 108 t for Mammut, 63 t for Wisent or 36 t for Marder. Approach a wide solid wall squarely. Hold **W** to climb, release to hang and hold **S** to descend. Crab and Hunter tilt into the wall as the legs take hold. Both front drives must work. An overhang or unsupported rim blocks the final pull.

**Troops.** Stop on dry ground with space behind. With Feuersturm, **Ctrl + G** operates the Mammut-K ramp. Other Mammut-K builds use **G** to load when empty or unload when occupied, **Ctrl + G** to add troops. Other Striders use **Ctrl + G** for both directions. Repeat to close the ramp. Wulf Infantry take one space each. Heavy Wulfs and Brandwache take two. Strider carries up to ten single-seat troops in free bays. The standard rotating mount has at most four ring slots. TPMB has an integrated ring. Mammut and Wisent Striders can use a seven-slot dorsal cradle (±12°) or an eight-slot siege spine (±6°). The spine replaces the entire hold.

**Engineering.** As the driver, check the preview carefully. Grading clears **every block type** in the box, including trees from other mods, ore, containers, buildings and NH machinery. Server permissions and protected claims still apply. Water can flow back in. Bridge placement and automatic work have separate rules. Marder-P can cut a visible block within eight blocks. Aim and hold **Sprint + left click** for the point cutter, even with a custom gun. Right-click facing a short gap with solid banks to place a five-wide deck for two stores per missing block. Stock stores cover four complete rows. Approach within five blocks of the gap. On stationary Marder-P or Wisent-V, hold **Sprint + right click** to clear the entire box. Use your bound Sprint key (usually Left Ctrl, or Left Shift if swapped). Keep holding both controls until the pass is finished. Release during the 1.25-second preview to cancel. The cut starts four blocks ahead, follows the nearest cardinal direction and clears blocks without harvesting their materials. The two volumes are 13 × 16 × 9 and 21 × 24 × 12 respectively.

## Service and field recipes

- **Inspect and repair.** Dismount and sneak-right-click empty-handed for ten module readings. At 86–100 / 60–85 / 30–59 / 1–29 / 0% condition, output is 100 / 80 / 55 / 25 / 0%. Park and repeat with iron for 24 repair points plus 2.5% hull HP, or Refined Alloy for 90 points plus 12%. The worst module gets priority. A repair unit slowly restores modules when parked out of combat.
- **Reload.** Craft a field ammunition rack with redstone dust in the centre and four iron ingots above, below, left and right. Place it within 12 blocks and right-click with **32 stone or cobblestone**. One charge refills one eligible walker, prioritising the lowest reserve. Let salvos finish first.
- **Crew and delivery.** The driver can take over a crewed machine. On dismount, a surviving operator takes over. Use a Wulf Infantry Spawn Egg on the vehicle to fill a vacant advanced crew seat. For stalled deliveries stay near the hall, clear the central lane, check both welding clamps, road links, local charge and protected stone reserves.

## Command a walker squad

1. Press **Backslash** to open Operations. On **Squads**, choose one of eight groups and set the unit filter to **Walkers**. Shift-click a vehicle to add it or remove it. **Recruit nearby** adds up to eight available units near your mark. Each group holds 16. Pick a member and press **Set leader**.
2. On **Orders**, right-click the ground to mark it. **Move** and **Rally** spread walkers into separate positions. Allow a little braking distance for a loaded Mammut. **Hold position** stops the advance.
3. **Force fire → Confirm** directs the squad at your mark for up to 12 seconds. This can hit allies and buildings. Feuersturm attempts a full 24-round HE salvo even on empty ground. Keep the marker at least 20 blocks from each launcher. **Hold position** cancels further fire on the mark. Rockets already launched continue.
4. Boarding takes the walker out of squad control. After you dismount, its surviving crew can accept fresh orders. **Return to post** releases current orders and keeps the group. **Disband** clears the group.

## Eight personal weapons

**Reload on foot.** Hold the gun in your main hand. Release the trigger, let it cool and press **R** with an Energy Block in your inventory or offhand. Alternatively, use the gun on a placed Energy Block. One block fully refills one weapon. A full gun refuses the reload. Firing in Creative consumes no charge. Personal weapons, walker ammunition racks and district generators have separate supplies.

**Make four Energy Blocks.** Place one iron ingot in the centre of a crafting table, one copper ingot in each corner and redstone dust in each remaining slot.

Use **Research → Fabricate weapon** for the first six rows. Put materials in the main inventory or hotbar and leave a free slot. Select the intended Linecaster in your hotbar before upgrading it.

| Weapon | Shots per cell | How to obtain it |
|---|---:|---|
| Linecaster | 36 | 8 iron ingots, 4 copper ingots, 6 redstone dust, 2 amethyst shards |
| Donner | 24 | 12 iron ingots, 6 copper ingots, 8 gunpowder, 4 redstone dust |
| Lanze | 12 | 14 iron ingots, 1 spyglass, 6 amethyst shards, 1 redstone block |
| Linecaster Mk II | 28 | 1 Linecaster, 2 diamonds, 4 gold ingots, 2 redstone blocks |
| Keil ion accelerator | 10 | 1 netherite ingot, 4 blaze rods, 4 diamonds, 4 redstone blocks |
| Gewitter projector | 20 | 3 lightning rods, 3 copper blocks, 8 amethyst shards, 2 redstone blocks |
| Sonnenfeuer | 6 | Crafting table, available from the start. See layout below. |
| Konzept Shadow | 4 | Newhuman.CO Creative tab. Hold Use for three seconds to cut terrain or erase a target. |

**Sonnenfeuer recipe.** Top row • diamond, blaze rod, diamond. Middle • redstone block, netherite ingot, redstone block. Bottom • iron ingot, blaze rod, iron ingot.

**Choose your target.** Keil can penetrate three lined-up targets over 120 blocks. Solid cover stops the beam. Gewitter reaches 40 blocks, then arcs up to four times between exposed hostiles within eight blocks of one another. Donner’s two-shot reload cycles inside its 24-shot charge.

**Commander armour.** Centre the matching netherite piece in a crafting table. Place redstone dust above, a gold ingot on each side and a compass below the helmet, clock below the chestplate or iron ingot below leggings or boots. Wear the chestplate and sneak-use a terminal to pair the wrist console.

## Research index · 66 projects

Open **Walker Companion → Loadout → Research path → All 66 projects** for a checklist with prerequisites and costs. Ticking a project there only updates your planning session. The seven branches below use the in-game project names.

- **Industry (9)**  Calibrated drives · Servo synchronisation · Prefabricated joints · Modular formwork · Fire control I · Fire control II · Blueprint tooling I · Blueprint tooling II · Blueprint tooling III
- **Armoury (6)**  Linecaster · Donner shotgun · Linecaster Mk II · Lanze precision rifle · Keil ion accelerator · Gewitter projector
- **Modules (11)**  Light plating · Heavy plating · High-speed drive · High-torque drive · Long-range optics · Stabilised optics · Extra ammunition · Field repair kit · Smoke screen · Active protection · Autoloader
- **Guns (13)**  128 mm cannon · 150 mm cannon · 170 mm siege gun · Autocannon · Gauss rail cannon · Chain arc emitter · Rocket bank · Vehicle mortar · Open weapon carrier · Armoured casemate · TPMB support turret · Prism beam array · Feuersturm rocket battery
- **Chassis (10)**  Marder-S · Marder-J · Marder-P · Wisent-A · Wisent-F · Wisent-V · Mammut-A · Mammut-B · Mammut-K · Mammut-E Eisenfaust
- **Frames (12)**  Stilted quadruped · Low six-legged frame · Twelve-leg crawler · Reverse-knee biped · Short-range lift fans · Compact recon hull · Extended assault hull · Dorsal weapon mount · Frontal casemate · Light suspension · Plated suspension · Wall-climbing shoes
- **Systems (5)**  Search radar · Independent turret pair · Ammunition reserves · Fixed dorsal gun · Siege conversion
