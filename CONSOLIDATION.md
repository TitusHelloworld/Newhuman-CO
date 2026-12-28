# Newhuman.CO • Consolidation / 巩固阶段

## From one worker to a regional capital

The first worker chooses ground for a converter and starts the Standard Process. Four pioneers depart to establish the other basic factories. Each factory has room for ten workers, with four builders and six miners under normal conditions. When stone is scarce, workers can change jobs, revisit previous cuts and survey new ones. Keep the converter, exits and flight paths clear. A short delay while the crew surveys the next site is normal.

Each group of five builds one Zentrale. The three routes cycle **Mine → Air → Armour → Mine**, starting with the selected or random focus. Each new focus starts a fresh group of five factories. Across a complete build there are 15 basic factories, three regional centres, 17 satellite facilities and one Regional HQ.

| Focus | Airfields | War factories | Supermines | Zitadells | Neuron Nexus |
| --- | ---: | ---: | ---: | ---: | ---: |
| Mine | 0 | 1 | 2 | 1 | 1 |
| Air | 3 | 1 | 1 | 1 | 0 |
| Armour | 1 | 2 | 1 | 2 | 0 |

* The mining district works at 1.5 times the normal regional work rate. After the first Zentrale is online, the 640-stone upgrade lets workers take up to eight cuts at once. Local collectors reduce flights back to the converter.
* Roads connect sites, with bridges and lifts where needed. The simulation rotates limited chunk tickets for distant jobs. It advances with the server running. A closed game or paused integrated server stops progress.
* Offshore construction uses supports. To try a submerged starter, place a worker at least three blocks below the surface in deep, open water with room on the seabed. The crew can mine underwater. A submerged start alone does not guarantee room for the whole network.
* The mining garrison can train a **Brandwache** in place of two ordinary Wulfs. Flamethrowers are short-range weapons. Keep a clear line in front of the operator.
* A **Zitadell** stores reserves and has four long-range corner mortars. Their firing band is 56–144 blocks. The walls are not protection from friendly fire when the player is shooting.
* After the third district, follow the road to the **Regional HQ**. Explore the lobby, staircases, work floors, command office and stepped roof under the radar dishes. The office can staff 12 Wulfs and one unarmed commander. Staffing costs 64 stone per post and continues after construction.

## Field orders

Open the command console with **[**. Use **Tab** to switch views. Start with one squad and try holding a position, rallying or returning to base. Heavy crews need enough room and a clear line of fire. Use **J** to see what a unit is doing. Keep a clear exit in front of the factory.

**War Factory** • Right-click its console to select one of six crewed chassis. Queue up to four priority orders, or toggle automatic assembly. The foundry bills the hull and crew when a vehicle launches. If the queue waits, check the reserves, bay floor, ramps and parking spaces. See [Walker controls](WALKERS.md) for firing, resupply, driver takeover and emergency thrust.

## Neuron Nexus

The walled compound has three rotating bio-processors and a six-Wulf guard detail. Each processor supports its own Konzeptjäger. The first unit on a link costs 4,096 stone. The linked trooper keeps an energy reserve for a final jump home. Destroying a processor starts a short alarm and triggers a large explosion at the linked trooper. This can also happen after the trooper loads again.

**Creative equipment** • Wear all four pieces of Konzept armour and aim at a clear destination. **Z** shifts up to 24 blocks. The cooldown is 47 ticks. The armour stores 1,200 energy. A shift costs 20 and a charged shot costs 6. Stay within eight blocks of a live processor to recharge. Hold Use for three seconds to fire the Konzept Shadow. A hit can erase targets and turn matter into passable, damaging error blocks. They decay to air. The gap is permanent. Use a disposable world for experiments.

```mcfunction
/give @s newhuman:konzept_helmet
/give @s newhuman:konzept_chestplate
/give @s newhuman:konzept_leggings
/give @s newhuman:konzept_boots
/give @s newhuman:konzept_shadow
```

## Filmed save • 视频存档

Seed / 种子 **4143039542599**. The network completed 136,760 game ticks after the worker appeared, during the sixth Minecraft day. For this Creative copy, the daylight has been set to morning on that day. Natural mob spawning and weather are off. To enable them, run `/gamerule doMobSpawning true` and `/gamerule doWeatherCycle true`. Installed buildings, colony state, roads and terrain are from the original run. New crews can deploy as districts wake up.

| View / 地点 | Creative flight / 创造飞行传送指令 |
| --- | --- |
| Founder / 第一座工厂 | `/tp @s 1626 89 933 180 34` |
| Mine / 矿业中枢 | `/tp @s 1696 96 1017 180 30` |
| Nexus / 神经枢纽 | `/tp @s 1754 82 1093 180 30` |
| Air / 航空中枢 | `/tp @s 2112 98 1017 180 30` |
| Armour / 装甲中枢 | `/tp @s 1828 105 1419 180 30` |
| Regional HQ / 区域总部 | `/tp @s 1942 95 1243 180 8` |

## 中文指南

**从一只工蜂开始**　工蜂会选址并部署转换器。第一座工厂派出四只先遣工蜂，分别建设四座新工厂。每座基础工厂最多十只工蜂，一般由四只负责建造、六只负责采矿。缺石料时会调整分工，回到旧矿区继续开采，必要时另开新矿。施工前要给闸门和飞行路线留出空间。

**三个区域**　每五座基础工厂共建一座中枢。首个区域可指定，也可随机。按矿业、航空、装甲的顺序循环，每次从五座新工厂重新开始。三个区域发展完成后建设区域总部。整个路网涵盖 15 座基础工厂、3 座中枢、17 处附属设施和 1 座总部。

| 区域 | 机场 | 战争工厂 | 巨型矿场 | 堡垒 | 神经枢纽 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 矿业 | 0 | 1 | 2 | 1 | 1 |
| 航空 | 3 | 1 | 1 | 1 | 0 |
| 装甲 | 1 | 2 | 1 | 2 | 0 |

* 矿业区域的作业效率为常规区域的 1.5 倍。中枢建成后可投入 640 石料升级工蜂，一次最多开采八格。矿场附近的收集装置可缩短运送距离。
* 远处工地会轮流加载部分区块继续作业。单人游戏暂停或服务器关闭时，建设也会暂停。跨越高差可用桥梁和升降机。
* 海上基地有支撑结构。想试试水下开局，可在开阔深海的水面下至少三格处放出工蜂，海床需要有足够空间。工蜂可以在水下采矿。
* 矿业中枢能用两个普通步兵名额换一名喷火兵。阶梯堡垒储备步兵，四角各有一座远程迫击炮，射程为 56 至 144 格。
* 最后一段公路通往区域总部。可以从大堂沿楼梯进入办公区、指挥官办公室，参观斜顶和雷达天线。总部最多部署 12 名狼式步兵和 1 名不持枪的指挥官，每个岗位消耗 64 石料。竣工后驻军仍会陆续到位。

**指挥与生产**　按 **[** 进入指挥台，按 **Tab** 切换视图。可先试试驻守、集结和返回。重型单位需要足够的机动空间和射界。按 **J** 检查当前任务。在战争工厂右键控制台，可选六款步行机，最多排四个优先订单，也可切换自动生产。出厂时结算载具和驾驶员费用。若排队不动，请检查石料、地面导管、坡道及停车位。

**神经枢纽与概念装甲**　围墙内有三台旋转的生物处理器和六位守卫。每台处理器独立连接一名概念猎兵，首位猎兵消耗 4,096 石料。猎兵会保留最后一次传送所需的能量返航。处理器被摧毁后，短暂警报结束时，对应猎兵会在自身位置引爆。猎兵所在区块重新加载后也可能触发。

穿齐上方四件概念装甲，瞄准安全落点按 **Z**，最远传送 24 格，冷却 47 刻。装甲储能 1,200，传送消耗 20，概念武器开火消耗 6。靠近正常运转的处理器八格以内即可补能。长按使用键三秒发射概念之影，命中区域会产生可穿行、有伤害的错误方块，随后衰减为空气，地形不会自行恢复。

**视频存档**　上表是创造飞行模式下的参观坐标。第一只工蜂出现后经过 136,760 个游戏刻，工程于第六个游戏日完成。为方便参观，示例存档的光照调整为当天上午，保留原始建筑、地形、道路和生产进度。自然刷怪与天气变化默认关闭，可用上方两条指令恢复。
