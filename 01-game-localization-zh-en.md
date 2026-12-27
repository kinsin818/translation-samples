# Sample 01 — Game Localization (Chinese → English)

UI strings, quest text, and story dialogue from a fictional mobile RPG. Variables in braces, markup tags, and line-break codes are preserved exactly. Length limits given in the source notes are respected in the translation.

## 1. UI strings

| Key | Source (zh-CN) | Translation (en) |
| --- | --- | --- |
| `btn_start` | 开始游戏 | Play |
| `btn_continue` | 继续游戏 | Continue |
| `btn_settings` | 设置 | Settings |
| `btn_claim` | 领取 | Claim |
| `btn_claim_all` | 一键领取 | Claim All |
| `label_level` | 等级 {level} | Lv. {level} |
| `label_stamina` | 体力 {current}/{max} | Stamina {current}/{max} |
| `msg_welcome_back` | 欢迎回来，{player}！ | Welcome back, {player}! |
| `msg_stamina_full` | 体力已恢复满，快去冒险吧！ | Your stamina is full. Time to head out! |
| `msg_not_enough_gems` | 钻石不足，还差 {count} 颗。 | Not enough gems. You need {count} more. |
| `msg_item_obtained` | 获得 {item_name} ×{count} | Obtained {item_name} ×{count} |
| `msg_level_up` | 恭喜升级到 {level} 级，解锁新技能：{skill_name} | Level {level} reached! New skill unlocked: {skill_name} |
| `msg_daily_reset` | 每日任务将在 {hours} 小时 {minutes} 分钟后刷新。 | Daily quests reset in {hours}h {minutes}m. |
| `msg_server_maintenance` | 服务器将于 {date} {time} 进行维护，预计持续 {duration} 小时，维护期间无法登录。 | Server maintenance is scheduled for {date} at {time} and is expected to last {duration} hours. You will not be able to log in during maintenance. |
| `tip_first_purchase` | 首充任意金额，即可领取限定坐骑。 | Make your first purchase of any amount to claim an exclusive mount. |
| `warn_delete_save` | 删除存档后将无法恢复，确定要继续吗？ | Deleted save data cannot be recovered. Continue? |

### Plural handling

Chinese has no plural inflection, so count-based strings are split into singular and plural forms in English:

| Key | Source (zh-CN) | Translation (en) |
| --- | --- | --- |
| `msg_enemies_remaining_one` | 还剩 {count} 个敌人 | {count} enemy remaining |
| `msg_enemies_remaining_other` | 还剩 {count} 个敌人 | {count} enemies remaining |
| `msg_days_left_one` | 活动还剩 {count} 天 | {count} day left in the event |
| `msg_days_left_other` | 活动还剩 {count} 天 | {count} days left in the event |

## 2. Quest text

**原文**

> **主线任务：夜市的灯火**
>
> 夜市开张在即，老掌柜的招牌却被昨夜的风吹坏了。去城西的木匠铺取一块新木板，再到染坊买一匹红布，赶在天黑之前把招牌修好。
>
> 目标：收集木板（{current}/{required}）；收集红布（{current}/{required}）；与老掌柜对话。
>
> 奖励：经验值 ×500，金币 ×1,200，夜市声望 +10。

**Translation**

> **Main Quest: Lights of the Night Market**
>
> The night market opens tonight, but last night's wind tore down the old shopkeeper's signboard. Pick up a new wooden board from the carpenter's shop in the west of town and a bolt of red cloth from the dye works, then repair the signboard before dark.
>
> Objectives: Collect wooden boards ({current}/{required}); collect red cloth ({current}/{required}); speak with the old shopkeeper.
>
> Rewards: 500 EXP, 1,200 gold, Night Market reputation +10.

## 3. Story dialogue

**原文**

> **老掌柜：** 哟，{player}，你可算来了。再晚一刻，我这摊子今晚就得摸黑开张。
>
> **主角：** 木板和红布都带来了。您看看，尺寸对不对？
>
> **老掌柜：** 对，对，就是这个尺寸。唉，这招牌跟了我三十年，风吹雨打都没倒过，偏偏昨夜……
>
> **主角：** 招牌修好了，字还是原来的字。您放心，今晚的灯，一盏都不会少。
>
> **老掌柜：** 好，好。等夜市散了，我请你吃我家祖传的铁板烧——不收钱，管够！

**Translation**

> **Old Shopkeeper:** Ah, {player}, there you are. Any later and I'd have been opening my stall in the dark tonight.
>
> **Protagonist:** I've brought the board and the red cloth. Have a look — are the sizes right?
>
> **Old Shopkeeper:** Perfect, just right. That signboard has been with me for thirty years. Wind and rain never brought it down, and then last night of all nights...
>
> **Protagonist:** It's repaired, and the lettering is the same as before. Don't worry — every lantern will be lit tonight.
>
> **Old Shopkeeper:** Good, good. When the market closes, dinner is on me: my family's teppanyaki, passed down for generations. Eat as much as you like!

## 4. Terminology

| 中文 | English | Note |
| --- | --- | --- |
| 体力 | stamina | Resource consumed to enter stages; not "energy" |
| 钻石 | gems | Premium currency |
| 金币 | gold | Standard currency |
| 经验值 | EXP | Abbreviated in reward lists |
| 声望 | reputation | Faction standing |
| 主线任务 | main quest | |
| 每日任务 | daily quests | |
| 坐骑 | mount | |
| 存档 | save data | |
| 首充 | first purchase | Marketing term; rendered descriptively |
| 掌柜 | shopkeeper | |
| 招牌 | signboard | |
| 夜市 | night market | |
