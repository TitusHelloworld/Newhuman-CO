# Newhuman.CO  |  Panzer Korps  ·  装甲军团

Edit a copy of this sheet to propose changes. These are the original factory ratings before equipment, research and damage. Editing this Markdown file alone does not change the game.

可直接在副本中修改数值，作为调校方案。下表为出厂基础值，未计算改装、研究和受损的影响。此文档本身不影响游戏。

## Hulls  /  车体

HP is total vehicle health. Armour is a rating, measured in armour points. Speed is in blocks per second, range in blocks. Crew counts Wulf pilots. Mass is in tonnes. Stone and power are the production costs of one stock vehicle. Seconds measure fabrication once powered, excluding power delivery.

HP 为整车生命值，护甲为防御属性点。速度单位为格/秒，射程单位为格。乘员指驾驶所需的狼式士兵，质量单位为吨。石料与电力为生产一辆制式车的消耗，工时从供电完成后算起。

| Model / 型号 | HP | Armour / 护甲 | Speed / 速度 | Range / 射程 | Crew / 乘员 | Mass / 吨 | Stone / 石料 | Power / 电力 | Seconds / 秒 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Mammut-A | 3400 | 29 | 3.80 | 210 | 2 | 96 | 3200 | 768 | 60 |
| Mammut-B | 3000 | 27 | 3.35 | 280 | 3 | 96 | 3840 | 896 | 75 |
| Mammut-K | 3200 | 28 | 3.65 | 206 | 3 | 96 | 4096 | 1024 | 90 |
| Mammut-E | 4800 | 30 | 3.10 | 175 | 3 | 96 | 4480 | 1280 | 105 |
| Wisent-A | 1740 | 25 | 5.65 | 158 | 2 | 56 | 1600 | 512 | 30 |
| Wisent-F | 1520 | 23 | 5.80 | 196 | 2 | 56 | 1792 | 640 | 35 |
| Wisent-V | 1510 | 23 | 5.66 | 98 | 2 | 56 | 1536 | 384 | 30 |
| Marder-S | 680 | 17 | 9.60 | 212 | 1 | 32 | 800 | 256 | 15 |
| Marder-J | 890 | 20 | 9.35 | 143 | 1 | 32 | 960 | 384 | 18 |
| Marder-P | 960 | 21 | 7.60 | 94 | 1 | 32 | 1024 | 384 | 20 |

## Main weapons  /  主武器

Damage is the nominal direct hit per projectile, before armour or splash. The cooldown starts after firing. Charging, seeking, alignment and service take extra time. At normal game speed, 20 ticks last one second. Automatic barrels fire in sequence unless a paired mode is selected.

伤害为单枚弹丸直击的基础值，未计算护甲和溅射。射后冷却不包含蓄力、索敌、瞄准和补给时间。正常游戏速度下 20 刻为一秒。多管速射武器交替射击。

| Model / 型号 | Station / 武器 | Damage per hit / 单发伤害 | Cooldown ticks / 冷却刻数 | Seconds / 秒 |
|---|---|---:|---:|---:|
| Mammut-A | Twin pulse, alternating / 双联脉冲交替射击 | 3300 | 37 | 1.85 |
| Mammut-A | Coupled / 双炮齐射 | 2 × 4600 | 82 | 4.10 |
| Mammut-B | 380 mm HE / 高爆 | 5800 | 120 | 6.00 |
| Mammut-B | 380 mm AP / 穿甲 | 7200 | 120 | 6.00 |
| Mammut-K | Command / 指挥炮 | 4200 | 70 | 3.50 |
| Mammut-E | Plasma / 等离子炮 | 5200 | 66 | 3.30 |
| Wisent-A | Assault / 双联突击炮 | 260 | 4 | 0.20 |
| Wisent-F | Anti-air / 四联防空炮 | 48 | 1 | 0.05 |
| Wisent-V | Self-defence / 自卫机炮 | 60 | 3 | 0.15 |
| Marder-S | Scout pulse / 侦察脉冲炮 | 110 | 3 | 0.15 |
| Marder-J | Pursuit / 追击炮 | 65 | 3 | 0.15 |
| Marder-P | Twin guns / 双联机炮 | 48 | 4 | 0.20 |

Mammut-A uses demolition rounds in both modes. Marder-P’s 48 damage applies to its guns. Use Sprint + left-click to cut terrain.

Mammut-A 两种射击模式均使用爆破弹。Marder-P 的 48 点伤害属于机炮，切割地形请按住疾跑键并按左键。

## Main gun options  /  主炮改装

G0 is the stock gun above. G1–G10 are the designer’s gun choices. Slots cover the gun alone. The mass and stone columns give changes from G0, before changing the turret or chassis. Range is measured with stock sensors. A plus sign in the range column adds to the hull rating. A heavy turret adds 18 t and 288 stone and multiplies damage by 1.09.

G0 为上表制式武器，G1–G10 为设计器中的主炮选项。槽位仅计主炮，质量和石料为相对 G0 的增减，另换炮塔或底盘需单独计算。射程按制式传感器列出，带加号的数值在车体基础射程上累加。重型炮塔另加 18 吨和 288 石料，伤害乘以 1.09。

| ID | Weapon / 武器 | Slots / 槽位 | Δ t / 吨 | Δ stone / 石料 | Range / 射程 | Hit / 直击 | Cooldown / 冷却（刻） |
|---|---|---:|---:|---:|---:|---:|---:|
| G1 | 128 mm | 3 | +5 | +128 | +8 | ×1.30 | ×1.20 |
| G2 | 150 mm | 5 | +10 | +320 | +16 | ×1.65 | ×1.46 |
| G3 | 170 mm | 7 | +18 | +544 | +24 | ×2.05 | ×1.85 |
| G4 | Rotary cannon / 转管机炮 | 2 | −4 | +112 | 124 | 112 | 2 |
| G5 | Gauss rifle / 高斯炮 | 6 | +14 | +480 | 275 | 7600 | 90 |
| G6 | Rocket bank / 火箭巢 | 3 | +4 | +256 | 180 | 1250 | 9 |
| G7 | Arc generator / 电弧发生器 | 2 | +7 | +352 | 72 / 88 | 1250 | 10 |
| G8 | Mortar / 迫击炮 | 4 | +11 | +224 | 230 | 3800 HE | 72 |
| G9 | Prism array / 棱镜激光器 | 3 | +13 | +440 | 160 | 34/tick · 每刻 | Continuous / 持续 |
| G10 | Feuersturm / 火风暴 | 7 | +26 | +672 | 216 | 1250 HE / 1100 INC | 80/salvo · 每轮 |

### Cannon tuning  /  火炮调校

- **Mammut.** G1–G3 multiply the stock damage and cooldown, rounded to the nearest tick. Mammut-E switches to a 4200-damage demolition shell with a 66-tick base cooldown. Mammut-A’s paired shot charges for 24 ticks and requires both barrels. Its integrated gun fires singly.
- **猛犸系列。** G1–G3 按表中倍率调整伤害和冷却，冷却四舍五入至整刻。Mammut-E 改用基础伤害 4200、冷却 66 刻的爆破弹。Mammut-A 双炮齐射需蓄力 24 刻，改为一体式主炮后只能单发。
- **Wisent-A / Marder-J.** Use fixed values in place of the multipliers. Wisent-A G1 deals 2450 every 40 ticks, G2 deals 3500 every 56 ticks. Marder-J takes G1 only among these three, dealing 2100 every 46 ticks.
- **Wisent-A / Marder-J。** 这两款采用独立数值。Wisent-A 的 G1 为 2450 伤害、40 刻冷却，G2 为 3500 伤害、56 刻冷却。三种口径中 Marder-J 只支持 G1，伤害 2100，冷却 46 刻。
- **Sound / 音效。** G1 uses Panther’s cannon and mortar sounds together. G2 and G3 lower both pitches. 三种口径均叠加黑豹的火炮与迫击炮音效，口径越大音调越低。Pitch values / 音高（炮声 + 迫击炮声） · G1 **0.61 + 0.86** · G2 **0.55 + 0.74** · G3 **0.50 + 0.62**.

### Launchers, beams and TPMB  /  发射架、能量武器与 TPMB

- **G6 / G10.** Left-click fires a high arc. Hold Sprint as you fire for a direct trajectory. On Marder-P, Sprint + left-click operates the cutter, so use the high arc for G6. G6 holds 12 rockets and has a minimum range of 10 blocks.
- **G6 / G10。** 左键默认高抛，按住疾跑键再开火可直射。Marder-P 的疾跑键加左键用于切割，装备 G6 时请用高抛。G6 基础备弹 12 发，最小射程 10 格。
- **G10.** Fit a rotating heavy turret on a Bastion or Crab frame, Mammut-A or Mammut-K only. Minimum range is 20 blocks. Press **G** to cycle **8 HE → 24 HE → 24 incendiary**. The standard rack holds 24 rockets. It launches one every 2 ticks until the selected count or remaining ammo runs out. Press G mid-salvo to cancel. Recovery takes 80 ticks after the salvo ends.
- **G10。** 仅 Mammut-A、Mammut-K 可装，须用堡垒或岩蟹底盘配重型旋转炮塔。最小射程 20 格。按 **G** 切换 **8 发高爆 → 24 发高爆 → 24 发燃烧**。基础备弹 24 发，每 2 刻发射一枚，达到设定数量或弹药耗尽即停。连射中按 G 可中止，结束后冷却 80 刻。
- **G5 / G7 / G9.** G5 charges for 26 ticks and pierces aligned targets. G7 charges for 10 ticks and chains through up to four targets, retaining 72% damage per jump. Torque drive plus Tracking array gives G7 an 88-block sustained arc. Primary and secondary targets take 1250 / 550 on the first tick, then 154 / 68 each tick. Hold fire to keep G9 cutting.
- **G5 / G7 / G9。** G5 蓄力 26 刻，可贯穿同一直线上的目标。G7 蓄力 10 刻，最多命中四个目标，每次跳跃保留上一次伤害的 72%。同时安装大扭矩动力和追踪阵列可将 G7 变为射程 88 格的持续电弧。主目标和次级目标首刻各受 1250 / 550 伤害，此后每刻各受 154 / 68 伤害。按住开火键可维持 G9 光束。
- **TPMB.** A complete turret for Mammut-A, Mammut-K or Wisent-A. It takes four slots and replaces the main gun. Alternating barrels deal 185 per hit every 2 ticks. Four auxiliary missiles deal 1224 each with a 9-tick cooldown.
- **TPMB。** Mammut-A、Mammut-K 和 Wisent-A 可安装这座占用四槽的完整炮塔，替换原主武器。双管交替射击，每 2 刻一发，直击伤害 185。另备 4 枚导弹，每枚直击伤害 1224，冷却 9 刻。

### Siege ammunition  /  攻城弹药

Press **G** to cycle shells. Bracing takes 22 ticks. The 380 mm gun holds 24 shells. G8 carries 16, or 24 on Mammut-B. Mammut-K with G8 fires HE only. Marder vehicles cannot mount G5 or G8.

架炮需 22 刻。按 **G** 切换弹种。380 毫米攻城炮备弹 24 发，G8 备弹 16 发，装在 Mammut-B 上时为 24 发。Mammut-K 装 G8 时仅能发射高爆弹。Marder 系列不支持 G5 和 G8。

Each cell lists **direct hit / area damage / terrain blast power**. A direct hit replaces the area hit on the same target. Distance and cover affect splash. A dash means no separate direct hit or crater. Vanilla TNT has power 4. Power does not specify the number of blocks destroyed.

每格依次列出**直击伤害 / 范围伤害 / 地形爆炸威力**。同一目标命中后按直击结算，不重复叠加溅射。距离与遮挡影响溅射伤害。横线表示无独立直击或无弹坑。原版 TNT 威力为 4，实际破坏方块数取决于地形。

| Shell / 弹种 | Minimum / 最小射程（格） | Mammut-B · 380 mm | G8 · Mortar / 迫击炮 |
|---|---:|---:|---:|
| HE / 高爆 | 22 | 5800 / 2200 / 32 | 3800 / 1250 / 20 |
| AP / 穿甲 | 12 | 7200 / 820 / — | 4800 / 640 / — |
| Cluster / 集束 | 12 | — / 1100 / — | — / 720 / — |
| Thermal / 燃烧 | 14 | 4300 / 1550 / 16 | 3100 / 1050 / 12 |
| Napalm / 燃烧弹（凝固汽油） | 14 | 2600 / 740 / 12 | 1850 / 510 / 8 |

Rocket values use the same order. 火箭弹沿用上表顺序。**G6 / G10 HE 高爆** 1250 / 380 / 8 · **G10 INC 燃烧** 1100 / 315 / 8.

## Module output  /  模块出力

Each module has its own 0–100 HP, separate from vehicle HP. The ten readouts are hull, main gun, secondaries, power unit, director, utility and four leg sectors (front left, front right, rear left, rear right). The same bands apply to each. An 86-HP main gun works at full output. At 85 HP its output falls to 80%.

各模块的耐久独立计为 0–100 点，与整车生命值分开。十项读数依次为车体、主炮、副武器、动力组、火控、辅助设备，以及左前、右前、左后、右后四个支架。各项共用下表的分档。例如主炮耐久为 86 时仍满额工作，降至 85 时出力降至 80%。

| Remaining HP / 剩余耐久 | Output / 出力 |
|---|---:|
| 86–100% | 100% |
| 60–85% | 80% |
| 30–59% | 55% |
| 1–29% | 25% |
| 0% | 0% |

Output affects the function of the damaged part. A 37-tick main gun at 80% output takes **47 ticks** to cool down without an autoloader (37 ÷ 0.8, rounded up). At 0 HP it cannot fire. G9 scales its continuous damage with gun output. Director damage reduces range.

受损部件按各自功能结算。例如制式主炮冷却 37 刻，出力降至 80% 时，未装自动装弹机需冷却 **47 刻**（37 ÷ 0.8，向上取整）。耐久归零后无法开火。G9 按主炮出力降低持续伤害，火控受损会缩短射程。

For a standard walker, multiply rated speed by engine output and the **square of average leg output**. The twelve-leg Crawler compensates for some lost support before squaring.

标准机体的当前最高速度 = 额定速度 × 动力组出力 × **四个支架平均出力的平方**。十二足百节底盘在平方前会补偿部分支架损失。

With a healthy engine, a standard four-legged walker with three good legs and one destroyed leg reaches 56.25% of its rated speed. One intact leg gives 6.25%. A damaged engine reduces that speed further.

标准四足机体在引擎完好的情况下，损毁一条腿后可达到额定速度的 56.25%，仅余一条完好的腿时为 6.25%。引擎受损会进一步降低速度。

## Original chassis  /  经典底盘

Base prices exclude crew. These use the earlier, separate vehicle rules.

| Model | HP | Armour | Speed | Range | Base stone |
|---|---:|---:|---:|---:|---:|
| Luchs-A | 600 | 22 | 6.60 | 128 | 640 |
| Luchs-H | 750 | 22 | 6.05 | 192 | 960 |
| Luchs-R | 650 | 21 | 6.30 | 160 | 896 |
| Luchs-L | 270 | 13 | 11.80 | 140 | 384 |
| Windhund | 800 | 24 | 7.80 | 96 | 768 |
| Panther | 1450 | 26 | 6.15 | 176 | 1472 |
