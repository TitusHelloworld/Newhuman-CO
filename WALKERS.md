# Newhuman.CO 2.0.0 · Walker field manual

**Quick drive** • Place a walker spawn egg in an open Creative test world. Right-click with an empty hand. The camera moves independently of the gun. Watch the traverse indicators and use F5 to change views.

| Model | HP | Top speed¹ | Main gun travel² | Stone incl. pilot | Crew and equipment |
| --- | ---: | ---: | ---: | ---: | --- |
| Luchs-A | 600 | 6.6 | −57° to +65° | 704 | Wulf · twin pulsars, 64 grenades, machine gun |
| Luchs-R | 650 | 6.3 | −57° to +65° | 960 | Wulf · pulse gun, 96 rockets |
| Luchs-H | 750 | 6.05 | −19° to +72° | 1,024 | Wulf · artillery, cheek gun, exposed rear |
| Luchs-L | 270 | 11.8 | −57° to +65° | 512 | Springer · scout gun, jump suspension |
| Windhund | 800 | 7.8 | −57° to +65° | 832 | Wulf · rotary gun, smoke, six passenger spaces |
| Panther | 1,450 | 6.15 | −26° to +41° | 1,536 | Wulf · 128 mm Donnerkeil, coaxial gun |

¹ Blocks per second on flat roads at full health. Windhund caps at 7.15 off road. ² Limits relative to the vehicle. Pointing uphill, downhill or across a grade changes the reachable angles relative to the horizon.

## Driver controls

The camera looks freely. The scout gun stops **55°** to either side of the nose. A and R have **110°** per side and H has **105°**. Steer with A or D when the sight shows **TRAVERSE LIMIT**. The Panther and Windhund have full-circle turrets.

**Live fire** — When you pilot, the walker can hit allies and explosives can damage village blocks. An in-flight shot keeps the rules it had at launch. AI crews keep their safety checks. Luchs-L, A and R pulse hits give a small flash and smoke puff without extra splash damage or block destruction. Grenades, rockets and high explosives still break terrain. Use a copy of your world for firing practice.


* Right-click with an empty hand to take over. **F5** cycles views. Use chase or first person to fire. **Shift** dismounts and hands control back to the operator.
* **W / S** drive forward and reverse. **A / D** steer. **Space** brakes, or jumps in the Luchs-L. **R** requests a return to the assigned post. Steering or braking cancels the return.
* Aim with the mouse. **Left click** fires the main gun once it lines up. **V** toggles the optic or opens the Luchs-H overhead sight. A yellow **ELEV LIMIT** or **DEP LIMIT** means the requested shot exceeds the mount’s travel. Back away or reposition the hull. A low ridge can still catch the round.
* **X** activates a short, heading-locked boost. It can break blocks in front of you. Allow six seconds to cool down. When blocked, a crew will try to find a route and can make a powered hop after it checks the approach and the landing. Automatic clearance is limited to a small number of natural trunk blocks. A wide hull can still get stuck among dense trees or at a cliff. Take over and turn toward a clearing.
* **Luchs-A** — Right click fires a grenade at 7–72 blocks. Hold to repeat every 0.7 seconds. Hold the sprint key (default Ctrl) for the machine gun.
* **Luchs-R** — Press **G** for 2, 8 or 16 rockets. One right-click queues the whole salvo from at least 10 blocks away. Allow the launcher to slew onto target. The pods fire one rocket every 0.1 seconds.
* **Luchs-H** — Stop, press **V** and pan with the mouse or movement keys. Hold sprint to pan faster. Scroll to zoom. Use **G** to select HE, airburst or penetrator. Left click queues a shot while the legs brace. Watch the trajectory and clearance indicator. **V** returns to direct view. Right click fires the machine gun in direct view. Keep the exposed breech away from incoming fire.
* **Windhund** — Stop on dry ground and clear the ramp. **G** picks up infantry when empty or unloads passengers when occupied. **Ctrl + G** adds more. Press **G** again during loading to close the ramp. Heavy Wulfs occupy two spaces. Right click lays smoke.
* **Panther** — **G** switches between a flat-firing armour-piercing round and arcing HE. Right click fires the coaxial gun. Give the main gun at least 7 blocks for AP and 13 for HE. The 96-tick reload takes 4.8 seconds at normal speed.

### Panther ammunition

| Round | Direct damage | Effect |
| --- | ---: | --- |
| AP | 1,600 | Flat trajectory. The shell concentrates its damage on the struck target. Armour and resistance still apply. |
| HE | 950 | Arcing shot. Other targets within 12 blocks take up to 165 damage. Distance and cover reduce the blast. |

The HUD shows **128 mm AP** or **128 mm HE**. Switch with **G**. A direct HE hit counts once. The operator prefers HE for a group of at least three targets within eight blocks of the target, with a clear blast area and a range beyond 16 blocks. An isolated light target at close range draws coaxial fire.

## Terrain, supply and production

A manual drop of four blocks or more costs 2% of maximum health for each block beyond three. AI drivers try to avoid unsafe drops. All six walkers can climb individual three-block steps with room for the chassis. Approach straight or diagonally. Tall walls, overhangs and unsafe drops can rule out a route. The four amphibious walkers wade in shallow water and paddle with the cockpit exposed in deep water. Windhund swims at 2.45 blocks/s and Luchs-A, H and R at 2.16.

**Luchs-L and Panther sink.** AI crews seek dry routes and bridges. A player can drive either machine into water. Contact ejects the pilot and operator and disables the submerged hull. Drain the water for recovery. The scout can jump a narrow stream if it lands clear of the water.

### Munition · field ammunition rack

* Look for a rack at each bay entrance of the War Factory and a pair at the front of the Zentrale. Newly constructed racks start loaded. A rack built by maintenance starts empty.
* Craft an empty rack with redstone dust in the centre and four iron ingots above, below, left and right. Mine with a stone pickaxe or better to carry the rack and its current charge. The tooltip shows the exact count.
* Right-click with **32 stone** to fill a rack. Cobblestone and cobbled deepslate also work. Partial deposits count. The case shows zero, one, two or three gold cartridges at 0, 1, 16 and 32 stone respectively. A comparator reads 0–15.
* Drive within **12 blocks**. A full rack spends its charge once to top up one eligible magazine, starting with the lowest percentage and breaking ties by distance. Wait for the secondary cooldown or salvo to finish. The refill takes 1.4 seconds for 64 Luchs-A grenades or two Windhund smoke charges, and 2 seconds for 96 Luchs-R rockets. Even a small top-up consumes the full rack. Other weapons retain their firing cooldowns.

When set to automatic, each War Factory produces **A, A, H, R, L, L, A, Windhund, Windhund, Panther**, once per foundry. The ten vehicles cost 8,320 stone in total. Keep the lanes and floor conduits clear and the district loaded. The Zentrale reserves stone for workers and defenders. Destroyed hulls do not reopen paid slots. Right-click the console in a working foundry to queue a custom build. A standalone preview building has no production queue.

Creative spawn eggs include an operator. Command-summoned hulls can be driven empty. Right-click an empty hull with a Wulf egg, or a Springer egg for a scout, to provide an operator. Use a spare world for live fire. High explosives reshape terrain and can hit allies.

---

# 新生人类公司 2.0.0 · 步行机驾驶手册

**快速试驾**　在空旷的创造模式测试世界用刷怪蛋放出步行机，空手右键接管。镜头和炮塔转角各自独立，请留意转向提示，用 F5 切换视角。

| 机型 | 生命值 | 平地极速（格／秒） | 俯仰角 | 含驾驶员石料 | 配置 |
| --- | ---: | ---: | ---: | ---: | --- |
| 猞猁 A | 600 | 6.6 | −57° 至 +65° | 704 | 双联脉冲炮、64 枚榴弹、机枪 |
| 猞猁 R | 650 | 6.3 | −57° 至 +65° | 960 | 脉冲炮、96 枚火箭弹 |
| 猞猁 H | 750 | 6.05 | −19° 至 +72° | 1,024 | 重炮、近防机枪、开放式炮尾 |
| 猞猁 L | 270 | 11.8 | −57° 至 +65° | 512 | 跳跃机构、侦察炮、跃击空降兵驾驶 |
| 灵缇 Windhund | 800 | 7.8 | −57° 至 +65° | 832 | 转管机枪、烟幕、六个载员位 |
| 黑豹 Panther | 1,450 | 6.15 | −26° 至 +41° | 1,536 | 128 毫米主炮、同轴机枪 |

**助推与落差**　按 **X** 朝机体前方短时助推，可破坏路径上的方块，冷却六秒。驾驶员受阻时会尝试绕行，也会在确认航线和落点后助推越障。自动破障只清除少量自然树干。密林或悬崖仍可能卡住宽车体，建议接管后朝空地转向。玩家驾驶时可以驶下悬崖，落差从四格起造成伤害。

**基础驾驶**　空手右键接管，按 F5 切换视角，按 Shift 离开，原驾驶员恢复操纵。W／S 前进与倒车，A／D 转向。空格刹车，侦察型按空格跳跃。按 R 自动返回驻守点，转向或刹车可中断返回。

**水平射界**　观察视角可以自由转动。猞猁 L 型左右各 55°，A、R 型各 110°，H 型各 105°。出现 TRAVERSE LIMIT 时请按 A 或 D 转动车身。黑豹和灵缇可全向旋转炮塔。

**实弹提醒**　玩家驾驶时可以击中友军，爆炸也能破坏村庄方块。炮弹沿用发射时的规则。自动驾驶员会进行安全检查。猞猁 L、A、R 的脉冲炮命中会闪光并冒烟，不附加范围伤害，也不破坏方块。榴弹、火箭弹与高爆弹仍会破坏地形。建议复制存档后再试射。

**瞄准**　在第一人称或后方跟随视角中，鼠标瞄准，左键开火，V 开镜。表中角度以车身为基准，斜坡会改变对地射角。看到黄色 ELEV LIMIT 或 DEP LIMIT 时，主炮已到仰角或俯角极限，请后退或调整车身。山脊也能挡住炮弹。

* **猞猁 A**　右键发射榴弹，射程 7 至 72 格，按住可每 0.7 秒发射一枚。按住疾跑键（默认 Ctrl）使用机枪。
* **猞猁 R**　按 G 切换 2、8 或 16 发齐射，距离目标至少 10 格时点按一次右键即可排入整轮齐射，等待发射器转到目标方向，齐射间隔为每枚 0.1 秒。
* **猞猁 H**　停车后按 V 打开俯视炮瞄，鼠标或移动键平移，按住疾跑加速，滚轮缩放。按 G 切换高爆、空爆、穿甲，左键提交射击指令，等待支撑就位。注意弹道净空提示。再按 V 返回直瞄，右键操控近防机枪。避免把开放式炮尾暴露给敌人。
* **灵缇**　在陆地停稳并留出尾门空间。空载时按 G 接人，有乘员时按 G 放人，Ctrl + G 继续接人。装载期间再按 G 关闭尾门。重装兵占两席。右键释放烟幕。
* **黑豹**　按 G 切换直射穿甲弹和曲射高爆弹，右键使用同轴机枪。穿甲弹至少留 7 格，高爆弹至少留 13 格。正常游戏速度下主炮装填需 4.8 秒。

**主炮伤害**　HUD 显示 128 mm AP 或 128 mm HE。穿甲弹直击基础伤害 1,600，护甲和抗性仍会生效。高爆弹直击伤害 950，不重复计算爆炸伤害。半径 12 格内的其他目标最多受到 165 点伤害，随距离和遮挡衰减。驾驶员遇到至少三名敌人聚集、距离超过 16 格且爆区安全时，会优先选用高爆弹。

**通行**　六款步行机都能正向或斜向跨越单级三格台阶，需要留出车体和腿部空间。猞猁 A、H、R 型与灵缇可浅水涉渡、深水划行，水上速度分别为每秒 2.16 格与 2.45 格。猞猁 L 型和黑豹的自动驾驶员会选择陆路或桥梁。玩家可以直接驶入水中，触水时乘员弹出，机体下沉。排干积水后才能重新登机。侦察型可以跳过窄河，落点要选在对岸的陆地上。

**野战弹药补给箱**

* 战争工厂两座机库门边、区域中枢正门附近各有一对满载的补给箱。维修补建的箱子为空。
* 合成时将红石粉放在中央，上下左右各放一枚铁锭。用石镐或更好的镐采集可以带走箱子及剩余石料。物品提示显示具体数量。
* 手持石料右键装填，共需 **32 份**，圆石和深板岩圆石也可以，支持分次投入。装填至 1、16、32 份时分别显示一、二、三枚金色弹药。比较器信号为 0 至 15。
* 驶入 **12 格** 范围，等待副武器冷却或齐射结束。满箱会优先补满余弹比例最低的一台步行机，比例相同时优先选择距离近的。猞猁 A 型 64 枚榴弹、灵缇两枚烟幕弹装填需 1.4 秒，猞猁 R 型 96 枚火箭弹需 2 秒。哪怕只缺一枚也会消耗整箱石料。其他武器沿用原有冷却规则。

**生产**　右键已投产的战争工厂控制台，可点选载具或切换自动生产。自动模式下，每座战争工厂依次生产 A、A、H、R、L、L、A、灵缇、灵缇、黑豹，共 8,320 石料，含驾驶员。请保持工位和出口畅通、地面导管完整、区块处于加载状态。总部会优先为工蜂和守军预留石料。已生产的载具损失后不会重复补造。单独预览的工厂没有生产队列。

创造模式的刷怪蛋自带驾驶员。指令召唤的空机可由玩家直接驾驶，也可以手持狼式步兵刷怪蛋右键补充驾驶员，侦察型需使用跃击空降兵刷怪蛋。实弹会破坏地形并可能误伤友军，推荐复制存档再试射。
