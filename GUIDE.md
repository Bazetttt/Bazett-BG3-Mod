# Bazett · 职业与装备手册 / Class and equipment guide

模组作者 / Mod author — Astolfo · 图像素材来源 / Image source — Mooncell

[安装说明 / Installation](INSTALLATION.md)

## 01. Introduction — 模组介绍

本模组为巴泽特·弗拉加·马克雷密兹（Bazett Fraga McRemitz）加入一个独立主职业，以专属主动技能、被动能力、三色卡和NP构成战斗体系，并包含八件专属装备。不会向其他原版职业的升级列表添加法术。版本：**1.0**。

This mod adds a standalone main class for **Bazett Fraga McRemitz**, built around exclusive active abilities, passives, Command Cards and NP, together with eight signature items. It does not add spells to vanilla class progression lists. Version: **1.0**.

## 02. Features — 职业特色

### 基础定位 / Class basics

以徒手近战、连续攻击与受击反击为核心。主要属性为敏捷，职业施法属性为感知；部分伤害也受力量影响。初始基础生命10，后续每职业等级增加6，另计体质修正。徒手攻击视为魔法攻击；对法术获得护甲等级与豁免各+4。

An unarmed melee class focused on sustained attacks and retaliatory strikes. Dexterity is the primary ability, Wisdom the class spellcasting ability; some damage also scales with Strength. Base HP is 10 at first level and +6 per subsequent class level, before Constitution. Unarmed strikes are magical; AC and saving throws against spells gain +4.

徒手基础伤害骰按Bazett职业等级成长：1–2级1d4；3–5级1d6；6–8级1d8；9–11级1d10；12级1d12。  
The unarmed base die scales with Bazett level: 1d4 at 1–2, 1d6 at 3–5, 1d8 at 6–8, 1d10 at 9–11, and 1d12 at 12.

### 三色卡 / Command Cards

三色卡要求主手未持武器。它们是独立攻击选项，不需要随机抽牌。  
Command Cards require an empty main hand. They are selectable attacks, not randomly drawn cards.

| 能力 / Ability | 中文效果 | English effect |
|---|---|---|
| Buster / 红卡 | 1动作；徒手钝击，加上随等级成长的额外钝击、力量加成和固定穿刺附伤；使用时恢复1 NP。 | 1 Action; unarmed bludgeoning plus scaling bludgeoning, Strength scaling and flat piercing damage; restores 1 NP on use. |
| Arts / 蓝卡 | 徒手攻击；额外穿刺伤害含2倍敏捷修正；命中恢复3 NP，推动目标6米并获得移动剑舞后续机会。 | Unarmed attack with additional piercing damage including twice Dexterity modifier; a hit restores 3 NP, pushes the target 6 m and enables the Mobile Flourish follow-up. |
| Quick / 绿卡 | 1动作，最远9米突进；徒手钝击与成长穿刺附伤；命中恢复2 NP、3米移动力，暴击阈值降低1，持续1回合。 | 1 Action, up to 9 m rush; unarmed bludgeoning and scaling piercing damage; a hit restores 2 NP and 3 m movement and reduces the critical threshold by 1 for 1 turn. |
| Extra Attack / 额外攻击技能 | 1附赠动作进行徒手攻击；不同于5级和9级获得的额外攻击职业被动。 | An unarmed attack costing 1 Bonus Action; separate from the Extra Attack class passives gained at levels 5 and 9. |

### NP与宝具 / NP and Noble Phantasm

NP在3级解锁，上限4；5级升至7；8级升至10，短休恢复。三色卡、海神之卢恩及头盔/服装的对应效果可以恢复NP；回复不会永久提高上限。

NP unlocks at level 3 with a maximum of 4, rising to 7 at level 5 and 10 at level 8. It replenishes on a Short Rest. Cards, Sea God's Runes and the helmet/clothing effects restore NP rather than permanently increasing its maximum.

| 能力 / Ability | 中文效果 | English effect |
|---|---|---|
| Fragarach / 逆光剑反击宝具 | 3级获得可开关反击；受到非自身来源伤害且至少有3 NP时，向攻击者发动Fragarach反击并消耗3 NP。反击包含雷电、挥砍、钝击和穿刺，随等级及敏捷成长，范围36米。 | Level 3 toggle: when damaged by another source with at least 3 NP, retaliates with Fragarach and spends 3 NP. Deals scaling lightning, slashing, bludgeoning and piercing damage, including Dexterity scaling, within 36 m. |
| Fragarach主动 / Active Fragarach | 5级解锁；1动作、2 NP，18米远程法术攻击，造成成长穿刺伤害。 | Unlocked at level 5; 1 Action and 2 NP, an 18 m ranged spell attack dealing scaling piercing damage. |
| 黑杯 / Black Grail | 开启后在进入战斗时启动强化：主动Fragarach额外3d8雷电，反击额外4d12雷电；同时前5回合在自身回合开始承受6力场伤害。关闭移除强化与自伤。 | When enabled before combat, activates on combat entry: active Fragarach gains 3d8 lightning and its counter gains 4d12 lightning; also takes 6 force damage at turn start for 5 turns. Switching it off removes the enhancement and self-damage. |

### 专属主动能力 / Exclusive active abilities

| 能力 / Ability | 中文效果 | English effect |
|---|---|---|
| 封印指定执行者 A / Sealing Designation Enforcer A | 1附赠动作；3回合内每回合开始恢复3d6 HP，徒手额外2d6火焰+2d6强酸，近战徒手攻击掷骰+2；5回合冷却。 | 1 Bonus Action; for 3 turns, heals 3d6 HP at turn start, adds 2d6 fire + 2d6 acid to unarmed damage and +2 to melee unarmed attack rolls; 5-turn cooldown. |
| 海神之卢恩 EX / Sea God's Runes EX | 1附赠动作；恢复5 NP，暴击阈值降低5，持续1回合；5回合冷却。 | 1 Bonus Action; restores 5 NP and lowers the critical threshold by 5 for 1 turn; 5-turn cooldown. |
| 赤枝的继承者 B / Heir of the Red Branch B | 1附赠动作；获得1回合无敌、3回合AC+5；4回合冷却。 | 1 Bonus Action; grants Invulnerability for 1 turn and +5 AC for 3 turns; 4-turn cooldown. |
| 海神的赐福 / Sea God's Blessing | 1动作，每长休一次；下一次技能或纯属性检定+99，随后消耗；不提供一般豁免加值。 | 1 Action, once per Long Rest; +99 to the next skill or raw ability check, then consumed; does not grant a general saving throw bonus. |
| 卢恩强化：速度 / Rune Enhancement: Speed | 1附赠动作，每长休一次；10回合内增加1点动作资源。 | 1 Bonus Action, once per Long Rest; adds 1 Action resource for 10 turns. |

5级和9级分别可选择一个前三项主动技能的免费动作强化：免除其附赠动作消耗，但保留冷却。其他主要被动及其获得等级见下表。  
At levels 5 and 9, select a free-action upgrade for one of the first three skills: removes its Bonus Action cost while retaining its cooldown. Other major passives and unlock levels are listed below.

## 03. Class Progression — 职业升级树

以下均为**Bazett职业等级**。技能与装备提供的附加效果不计入此表。  
All levels below are **Bazett class levels**. Equipment bonuses are separate.

| 等级 / Level | 解锁能力及具体效果 | Unlocks and effects |
|---|---|---|
| 1 | 三色卡与额外攻击技能、魔法徒手、成长徒手骰、对魔力（对法术AC/豁免+4）；敏捷/体质豁免熟练；简易武器、短剑、轻甲、中甲熟练；运动、调查、察觉、威吓熟练，另选2技能；创建时属性+2/+1。 | Cards and the Bonus Action attack, magical/scaling unarmed strikes, spell AC/save +4; Dexterity/Constitution save proficiency; simple weapons, shortswords, light/medium armour; Athletics, Investigation, Perception and Intimidation, plus 2 skill choices; creation ability bonuses +2/+1. |
| 2 | 封印指定执行者 A；神性：可开关的额外1d4光耀伤害。 | Sealing Designation Enforcer A; Divinity toggle adding 1d4 radiant damage. |
| 3 | NP上限4；Fragarach反击、海神之卢恩 EX；概念礼装：万华镜：先攻+10、免疫惊讶；海神加护对应成长伤害；感知豁免优势；选1技能专精；徒手骰1d6。 | NP maximum 4; Fragarach counter and Sea God's Runes EX; initiative +10 and Surprise immunity; Sea God damage scaling; Wisdom save advantage; 1 expertise choice; unarmed die 1d6. |
| 4 | 专长/属性提升；赤枝的继承者 B；骑乘：移动+9米、跳跃距离+6米、免疫坠落伤害；冠位追击技巧：攻击命中敌人后，对其攻击获得优势，持续3回合。 | Feat/Ability Improvement; Heir of the Red Branch B; +9 m movement, +6 m jump distance and no fall damage; attacks that hit an enemy mark it for 3 turns, granting the source advantage against it. |
| 5 | NP上限7；主动Fragarach；额外攻击（每动作2次符合条件的攻击）；起源弹开关：攻击拥有法师、术士、邪术师、牧师或吟游诗人等级的目标时获优势；选1免费动作强化及1技能专精。 | NP maximum 7; active Fragarach; Extra Attack (2 qualifying attacks per Action); Origin Bullet toggle grants attack advantage against targets with Wizard, Sorcerer, Warlock, Cleric or Bard levels; 1 free-action upgrade and 1 expertise choice. |
| 6 | 人间凶器：命中后3回合降低目标攻击/豁免/AC各2，并使其专注检定劣势；传承带原者 EX：暴击阈值降低3、重掷伤害骰的1或2并使用新结果；徒手骰1d8，Fragarach/红卡成长。 | Human Weapon: on hit, target attack rolls, saves and AC −2 plus concentration disadvantage for 3 turns; critical threshold −3 and damage rolls of 1 or 2 rerolled using the new result; unarmed die 1d8, Fragarach/Buster scaling. |
| 7 | 海神的赐福；徒手近战暴击增加1枚伤害骰。 | Sea God's Blessing; melee unarmed criticals gain 1 extra damage die. |
| 8 | 专长/属性提升；NP上限10；黑杯；安祖守护：每长休一次，在倒地替代状态触发时恢复最大生命值的一半。 | Feat/Ability Improvement; NP maximum 10; Black Grail; Anzu's protection, once per Long Rest, restores half maximum HP through its downed replacement. |
| 9 | 改善额外攻击替换原额外攻击（每动作3次符合条件的攻击）；快手：附赠动作+1；再选1免费动作强化；徒手骰1d10，Fragarach/红卡成长。 | Improved Extra Attack replaces Extra Attack (3 qualifying attacks per Action); Fast Hands: +1 Bonus Action; another free-action upgrade; unarmed die 1d10, Fragarach/Buster scaling. |
| 10 | 月灵髓液：进入战斗获得防死结界、3层势不可挡、10回合祝福及真实视域；卢恩强化：速度；选1技能专精。 | Volumen Hydrargyrum: combat entry grants Death Ward, 3 layers of Unstoppable, and Bless/Truesight for 10 turns; Rune Enhancement: Speed; 1 expertise choice. |
| 11 | 无新增选择或被动；保留既有能力和正常生命成长。 | No new selection or passive; retains existing abilities and normal HP progression. |
| 12 | 专长/属性提升；徒手骰1d12，红卡与Fragarach进一步成长。 | Feat/Ability Improvement; unarmed die 1d12 and further Buster/Fragarach scaling. |

**技能选择：**1级任选2项：体操、洞悉、医药、求生、隐匿、巧手。3/5/10级专精各选1项，范围为上述6项加运动、调查、察觉、威吓。  
**Skill choices:** choose 2 at level 1 from Acrobatics, Insight, Medicine, Survival, Stealth and Sleight of Hand. Expertise at levels 3/5/10 chooses 1 from those six plus Athletics, Investigation, Perception and Intimidation.

**多职业入口：**首次多职业进入Bazett时获得简易武器、短剑和轻甲熟练，以及1级的三色卡、成长/魔法徒手和对魔力。不会由该入口额外获得初始职业的中甲、豁免熟练、四项固定技能、两项技能选择或属性+2/+1。后续按Bazett职业等级成长；不会通过此入口补发初始套装。额外攻击叠加遵循游戏模式的原版规则。

**Multiclass entry:** grants simple weapons, shortswords and light armour, plus level-1 Cards, scaling/magical unarmed strikes and Magic Resistance. It does not grant the starting-class medium armour, save proficiencies, four fixed skills, two skill choices or +2/+1 ability selection. Further progression uses Bazett class level; this entry does not grant the starting equipment set. Extra Attack interactions follow the game's difficulty-mode rules.

## 04. Equipment — 八件专属装备

全部为**传奇 / Legendary**。下列Stats ID是数据定义；**RootTemplate UUID才是生成物品使用的模板编号**。英文装备名为说明译名。

All eight items are **Legendary**. Stats IDs identify data definitions; **RootTemplate UUIDs are the identifiers used to spawn items**. English item names are guide translations.

| 正式名称 / Name | 部位 / Slot | 核心效果 / Core effects |
|---|---|---|
| 光之子的头盔 / Child of Light's Helmet | 头部 / Helmet | 穿刺抗性；受击后未死亡且生命低于50%时，每短休一次恢复1 NP并获得10临时生命；可开关发光。 / Piercing resistance; once per Short Rest, when damaged while alive below 50% HP, restores 1 NP and grants 10 temporary HP; toggleable light. |
| 抹大拉的圣骸布 / Shroud of Magdalene | 披风 / Cloak | 每次死亡豁免+1d4；主动禁锢：1动作、每短休一次、9环标记但不消耗法术位；对活着的角色直接断专注并施加2回合禁锢，阻止移动、动作、附赠动作和反应，无初始命中/豁免检定。 / +1d4 to death saves; 1 Action, once per Short Rest, level-9 ability without a spell-slot cost: breaks a living character's concentration and restrains it for 2 turns, blocking movement, Actions, Bonus Actions and Reactions, without an initial attack/save roll. |
| 封印指定执行者的西服 / Sealing Designation Enforcer's Suit | 服装、躯干 / Clothing, Breast | 基础AC18，仍加入敏捷及其他加值，不视为护甲；成功通过非自身法术的豁免后恢复12 HP及1 NP。 / Base AC 18 plus Dexterity and other bonuses, not armour; a successful save against another source's spell restores 12 HP and 1 NP. |
| 巴泽特的皮手套 / Bazett's Leather Gloves | 手套 / Gloves | 近战徒手攻击额外1d10力场，攻击掷骰+1d4；徒手视为魔法。 / Melee unarmed attacks gain 1d10 force damage and +1d4 to attack rolls; unarmed strikes are magical. |
| 卢恩之戒 / Rune Ring | 戒指 / Ring | 受到非自身伤害后2回合：技能、纯属性与豁免检定+1d4，徒手伤害+2。 / For 2 turns after damage from another source: +1d4 to skill/ability checks and saves, +2 unarmed damage. |
| 第五天之戒 / Ring of the Fifth Day | 戒指 / Ring | 技能与纯属性检定掷出1时重掷并使用新结果；不是一般豁免或攻击优势。 / Rerolls skill/raw ability checks that roll 1, using the new result; not general save or attack advantage. |
| 时钟塔执行者印记 / Clock Tower Enforcer's Insignia | 护符 / Amulet | 授予敲击术与缓慢术，各消耗1动作，不消耗法术位；缓慢术仍遵循原技能专注要求。 / Grants Knock and Slow, each costing 1 Action and no spell slot; Slow retains its concentration requirement. |
| 马纳南的神靴 / Manannán's Divine Boots | 靴子 / Boots | 授予迷踪步（1附赠动作，无需法术位）；免疫配置的困难地形状态、麻痹、束缚、残废/腿筋/钉足及倒伏。 / Grants Misty Step (1 Bonus Action, no slot); immunity to the configured difficult-terrain statuses, paralysis, restraint, Crippled/Hamstring/Pin Down and Prone. |

| 装备 / Item | Stats ID | RootTemplate UUID |
|---|---|---|
| 头盔 / Helmet | `ARM_Bazett_ChildOfLight_Helmet` | `530349d4-c819-4f19-9f2c-632574ab067b` |
| 披风 / Cloak | `ARM_Bazett_HolyShroud_Cloak` | `826ce784-e825-498f-90e3-0911c4bfc202` |
| 西服 / Suit | `Bazett_cloth` | `2eb95e93-36a6-4cbf-aa56-3bf674514163` |
| 手套 / Gloves | `Bazett_Gloves` | `ae5bddf8-11ed-40e9-b3c0-b5220541d67f` |
| 卢恩之戒 / Rune Ring | `ARM_Bazett_RuneRing` | `b8338793-5138-40e5-a4da-4b9a030f220b` |
| 第五天之戒 / Fifth Day | `ARM_Bazett_Ring2` | `b1f9b422-3c50-4c18-ab11-2b629da42b92` |
| 护符 / Amulet | `ARM_Bazett_ClockTowerExecutor_Amulet` | `69ce7bcf-dd7a-4155-ab6f-7d44c5bddfb1` |
| 神靴 / Boots | `ARM_Bazett_Manannan_Boots` | `f8ddfec5-7cb9-48bc-b37a-eac2bc415e4d` |

## 05. Equipment Acquisition — 装备获取方式

**新角色：**创建时选择Bazett作为初始主职业，独立初始套装 `EQP_CC_Bazett` 自动提供全部八件装备，已通过实机测试。洗点、多职业和已有角色不会因此自动补发。

**New characters:** choose Bazett as the starting main class to receive all eight items through `EQP_CC_Bazett`, tested in game. This is not a retroactive grant for respecs, multiclass entry or existing characters.

**商人购买：**新旧存档均可使用的备用渠道；老存档商人获取已测试通过，不要求买家拥有Bazett职业。每位商人均出售完整八件，无需跑遍四人。

**Merchants:** a backup route for new and existing saves, tested in an existing save. No Bazett class requirement. Each merchant offers the complete set; visiting all four is unnecessary.

| 商人 / Merchant | 章节 / Act | 地点 / Location | 出售内容 / Stock |
|---|---|---|---|
| Arron（艾隆） | I | 翠绿林地 / Emerald Grove | 全部八件 / All eight |
| Lady Esther（埃斯特女士） | I | 修道院区域 / Rosymorn Monastery region | 全部八件 / All eight |
| Quartermaster Talli（军需官塔利） | II | 最后的曙光旅店 / Last Light Inn | 全部八件 / All eight |
| Fytz the Firecracker（炮仗菲兹） | III | 下城区 / Lower City | 全部八件 / All eight |

两个渠道可以并存；商人出售的额外副本不会替换已有装备。本版本不保证唯一出售或阻止刷新补货。  
Both routes coexist; merchant copies do not replace existing items. This version does not enforce unique ownership or prevent restocking.

## 06. Manual Item Recovery — 控制台手动补发

正常获取不需要控制台。仅手动补发需要可选工具 [Norbyte's Script Extender](https://github.com/Norbyte/bg3se)。安装SE后，在游戏 `bin` 目录的 `ScriptExtenderSettings.json` 中启用 `"CreateConsole": true`（保留其他已有设置），重启游戏并载入存档。切换到SE控制台窗口，按Enter，输入 `server` 后回车，再逐条执行下方所需命令。多人游戏由主机执行，物品进入主机角色背包，而非保证进入当前选中的队友背包。[控制台操作文档](https://github.com/Norbyte/bg3se/blob/main/Docs/API.md#se-console)

Normal acquisition needs no console. Manual recovery alone requires the optional [Norbyte Script Extender](https://github.com/Norbyte/bg3se). Enable `"CreateConsole": true` in `ScriptExtenderSettings.json` in the game's `bin` folder, preserving other settings; restart and load a save. Focus the SE console, press Enter, enter `server`, then execute the desired commands one at a time. In multiplayer the host executes them; items go to the host character, not necessarily the selected companion. [Console documentation](https://github.com/Norbyte/bg3se/blob/main/Docs/API.md#se-console)

每条命令生成1件并显示通知；重复执行会生成重复物品。命令使用RootTemplate UUID，不是Stats ID。四参数形式见 [TemplateAddTo说明](https://docs.baldursgate3.game/index.php?title=TemplateAddTo)。  
Each command adds one item with a notification; repeating it creates another copy. These are RootTemplate UUIDs, not Stats IDs. See the [four-argument TemplateAddTo reference](https://docs.baldursgate3.game/index.php?title=TemplateAddTo).

```lua
-- 光之子的头盔 / Child of Light's Helmet
TemplateAddTo("530349d4-c819-4f19-9f2c-632574ab067b", GetHostCharacter(), 1, 1)
-- 抹大拉的圣骸布 / Shroud of Magdalene
TemplateAddTo("826ce784-e825-498f-90e3-0911c4bfc202", GetHostCharacter(), 1, 1)
-- 封印指定执行者的西服 / Enforcer's Suit
TemplateAddTo("2eb95e93-36a6-4cbf-aa56-3bf674514163", GetHostCharacter(), 1, 1)
-- 巴泽特的皮手套 / Bazett's Leather Gloves
TemplateAddTo("ae5bddf8-11ed-40e9-b3c0-b5220541d67f", GetHostCharacter(), 1, 1)
-- 卢恩之戒 / Rune Ring
TemplateAddTo("b8338793-5138-40e5-a4da-4b9a030f220b", GetHostCharacter(), 1, 1)
-- 第五天之戒 / Ring of the Fifth Day
TemplateAddTo("b1f9b422-3c50-4c18-ab11-2b629da42b92", GetHostCharacter(), 1, 1)
-- 时钟塔执行者印记 / Clock Tower Enforcer's Insignia
TemplateAddTo("69ce7bcf-dd7a-4155-ab6f-7d44c5bddfb1", GetHostCharacter(), 1, 1)
-- 马纳南的神靴 / Manannán's Divine Boots
TemplateAddTo("f8ddfec5-7cb9-48bc-b37a-eac2bc415e4d", GetHostCharacter(), 1, 1)
```
