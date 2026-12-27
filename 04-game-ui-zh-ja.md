# Sample 04 — Game UI (Chinese → Japanese)

UI strings, system messages, and tutorial prompts from a fictional mobile game. Variables in braces are preserved exactly. Japanese wording follows the short, conventional phrasing used in Japanese mobile games rather than literal renderings of the Chinese.

## UI strings

| Key | Source (zh-CN) | Translation (ja) |
| --- | --- | --- |
| `btn_start` | 开始游戏 | ゲームスタート |
| `btn_continue` | 继续游戏 | つづきから |
| `btn_settings` | 设置 | 設定 |
| `btn_back` | 返回 | もどる |
| `btn_confirm` | 确定 | OK |
| `btn_cancel` | 取消 | キャンセル |
| `btn_claim` | 领取 | 受け取る |
| `btn_claim_all` | 一键领取 | まとめて受け取る |
| `btn_upgrade` | 升级 | レベルアップ |
| `btn_shop` | 商店 | ショップ |
| `label_level` | 等级 {level} | Lv.{level} |
| `label_stamina` | 体力 {current}/{max} | スタミナ {current}/{max} |
| `msg_welcome_back` | 欢迎回来，{player}！ | おかえりなさい、{player}さん！ |
| `msg_stamina_full` | 体力已恢复满，快去冒险吧！ | スタミナが全回復しました。冒険に出かけましょう！ |
| `msg_not_enough_gems` | 钻石不足，还差 {count} 颗。 | 宝石が不足しています。あと{count}個必要です。 |
| `msg_item_obtained` | 获得 {item_name} ×{count} | {item_name} ×{count} を入手しました |
| `msg_level_up` | 恭喜升级到 {level} 级，解锁新技能：{skill_name} | Lv.{level}にレベルアップ！新しいスキル「{skill_name}」を習得しました |
| `msg_daily_reset` | 每日任务将在 {hours} 小时 {minutes} 分钟后刷新。 | デイリーミッションは{hours}時間{minutes}分後に更新されます。 |
| `msg_login_bonus` | 登录第 {day} 天奖励 | ログイン{day}日目ボーナス |
| `warn_delete_save` | 删除存档后将无法恢复，确定要继续吗？ | セーブデータを削除すると元に戻せません。よろしいですか？ |
| `msg_connection_error` | 网络连接失败，请检查网络后重试。 | 通信エラーが発生しました。ネットワーク環境をご確認のうえ、再度お試しください。 |
| `msg_maintenance` | 服务器将于 {date} {time} 进行维护，维护期间无法登录。 | {date} {time}よりメンテナンスを実施いたします。メンテナンス中はログインできません。 |

## Tutorial prompts

**原文**

> 拖动屏幕可以移动视角，点击摊位可以查看详情。第一次开张之前，记得先给摊位补货：库存为零的摊位不会产生收入。每天的营业额会在打烊时结算，连续营业七天还能获得额外奖励。

**Translation**

> 画面をドラッグすると視点を移動でき、屋台をタップすると詳細を確認できます。初めて開店する前に、屋台への仕入れをお忘れなく。在庫がゼロの屋台からは売上が発生しません。1日の売上は閉店時に集計され、7日連続で営業すると追加ボーナスがもらえます。

**原文**

> 掷出骰子后，棋子会沿着夜市的街道前进。停在空摊位上可以买下它；停在其他玩家的摊位上，则需要支付过路费。凑齐同一条街的全部摊位，过路费将大幅提高。

**Translation**

> サイコロを振ると、コマが夜市の通りを進みます。空き屋台に止まると購入でき、他のプレイヤーの屋台に止まると通行料を支払います。同じ通りの屋台をすべて揃えると、通行料が大幅にアップします。

## Terminology

| 中文 | 日本語 | Note |
| --- | --- | --- |
| 体力 | スタミナ | Standard term in Japanese mobile games |
| 钻石 | 宝石 | Premium currency |
| 等级 | レベル（Lv.） | Abbreviated in labels |
| 每日任务 | デイリーミッション | |
| 存档 | セーブデータ | |
| 服务器维护 | メンテナンス | |
| 摊位 | 屋台 | Night-market stall |
| 补货 | 仕入れ | Restocking |
| 营业额 | 売上 | |
| 打烊 | 閉店 | |
| 骰子 | サイコロ | |
| 棋子 | コマ | Board-game piece |
| 过路费 | 通行料 | Rent paid when landing on another player's stall |
| 技能 | スキル | |
| 奖励 | ボーナス | For login and streak rewards |
