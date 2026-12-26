---
title: "版本说明"
---

加入我们的 [Discord 服务器](https://link.seria.moe/hb-dc)，即可在新版本发布时收到通知。

## v2026.12.26

### 新功能

- 《星布谷地》现已向所有人开放，无需成为赞助者也能添加《星布谷地》账号。
- (`/starmigo-market`) 新增指令，可查看你在《星布谷地》的作物价格和商店库存，浏览其他玩家在菜市看板和商店看板上的分享，并比较同服Hoyo Buddy用户的作物价格。分享你的星空码，就能看到可以去哪些星球出售作物。
- (`/settings`) 新增《星布谷地》设置：贡献市集数据（默认开启，绝不会显示你的名字和UID）和分享星空码（默认关闭）。
- (`/reminders`) 新增《星布谷地》提醒：商店心愿单物品有货、作物达到目标价格、作物即将更换，以及当天还没登录游戏时提醒你。
- (`/search`) 《崩坏：星穹铁道》强化角色的技能、行迹和星魂页面新增「角色强化」开关，默认显示强化后的版本。
- (`/profile hsr`) 新增艾莲和耀嘉音的卡片数据。

### 功能优化

- (`/mimo`) 每期旅行 Mimo 活动会自动选定你的《原神》账号，无需在HoYoLAB上设置，自动任务也能继续运行。如果你在多个服务器都有账号，请在 `/settings` 的旅行 Mimo 设置中选择一个。
- `/accounts`、`/check-in` 和 `/mimo` 中的设置按钮现在会直接打开设置菜单，`/check-in` 和 `/mimo` 还新增了通知设置按钮。
- (`/redeem`, `/gacha-log import`) 为支持自动兑换或自动导入抽卡记录的账号新增设置按钮。
- (`/notes`) 提醒按钮现在会打开完整的提醒菜单，可在其中切换账号和提醒类型。
- (`/notes`) 移除 `user` 选项。

### Bug修复

- (`/gacha-log view`) 修复了英文名称带有撇号的《原神》UP武器（如狼的末路，Wolf's Gravestone）被算作75/25失败的问题。
- (`/gacha-log view`) 不再显示集录祈愿的50/50结果，因为无法从抽卡记录中判断。
- (`/mimo`) 修复了赞助者的自动购买有时会错过补货瞬间的问题。
- (`/mimo`) 修复了活动结束时自动购买报错的问题。
- (`/challenge`) 修复了查看较早的挑战记录时的更多报错问题。
- (`/settings`) 修复了自动陪伴角色选择菜单的某一页只有少量角色时报错的问题。
- 修复了菜单内容已改变后，点击旧消息上的按钮会报错的问题。现在会提示你重新使用指令。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.20.0...v2026.12.26)。

## v1.20.0

### 新功能

- 新增《星布谷地》支持，包括 `/check-in`、`/stats`、`/web-events`、`/redeem` 和自动兑换。目前仅赞助者可添加《星布谷地》账号。
- (`/sponsor`) 新增赞助者福利：抢先体验新支持的游戏。
- (`/challenge zzz`) 新增拟境湮灭战和迷宫诡域卡片。
- (`/profile zzz`) 新增挽昼、卡芙卡和知更鸟的卡片数据，以及其皮肤和M6卡片数据。
- (`/profile zzz`) 新增挽昼、卡芙卡、知更鸟、克拉蕾、洛克茜、赛维里安和菲欧妮的动态角色图。

### 功能优化

- 机器人重启后，菜单仍可使用。已失效的菜单会提示你重新使用指令。
- (`/settings`) 重做了旅行 Mimo 设置：自动购买可选择购买所有货币类奖励，或只买其中最贵的一个；自动抽奖可设为只用自动购买用不到的积分（赞助者专属）；「最低保留积分」现在也对自动购买生效。
- (`/settings`) 在旅行 Mimo 设置中显示「补货秒抢」赞助者福利。
- (`/accounts`) 已达账号上限的非赞助者尝试添加账号时，会显示账号上限和赞助者福利，并提供「重新登录」按钮，用于更新已有账号。
- (`/characters`) 「每页角色数」按钮会显示当前数量。
- (`/build zzz`) 切换配装板块时直接更新同一条消息，不再发送新消息。
- (`/challenge genshin`) 幽境危战卡片的浅色主题改为更柔和的色调。
- 自动兑换遇到仅限其他地区使用的兑换码时，不再私信通知你。
- HoYoLAB返回临时网络错误时，自动任务不会再被停用，而是会重试。

### Bug修复

- (`/profile zzz`) 修复了显示挽昼时报错的问题，并修正了挽昼的暴击率。
- (`/profile zzz`) 修复了玩家未设置头像时报错的问题。
- (`/profile zzz`) 修复了代理人名称有时显示为内部ID（如 `Avatar_...`）的问题。
- (`/stats`) 修复了指令打开时未显示所选账号的问题。
- (`/challenge`) 修复了「显示UID」开关总是默认关闭的问题。
- (`/search`) 修复了武器、七圣召唤卡牌、书籍和光锥的结果在交互后按钮和菜单消失的问题。
- (`/search`) 修复了输入较低等级后，《崩坏：星穹铁道》角色的技能等级上限随之降低的问题。
- (`/accounts`) 修复了编辑昵称后，账号菜单仍显示旧昵称的问题。
- (`/mimo`) 最后一次抽奖后，抽奖按钮会被禁用。
- 修复了「下一页」按钮会超出最后一页的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.19.0...v1.20.0)。

## v1.19.0

### 新功能

- (`/diary`) 新增《崩坏：星穹铁道》支持。
- (`/diary`) 保留你查看过的月份，HoYoLAB不再提供这些月份后仍可选择（HoYoLAB只保留最近3个月）。
- (`/accompany`) 新增全部角色总览，可在其中添加或移除自动陪伴的角色。未选择角色时默认打开总览。
- (`/accompany`) 新增「阅读文章」按钮，可完成每日阅读任务获得陪伴值。赞助者的自动陪伴现在也会自动阅读文章。
- (`/profile hsr`) 角色卡片和队伍卡片上会显示奇缘星魂。
- (`/profile hsr`) 新增星神★阿哈的卡片数据。
- (`/accounts`) 使用邮箱和密码登录时，可重新发送验证邮件。

### 功能优化

- (`/diary`) 显示你的日均收入，并按日均收入比较各月份，让当月的比较更公平。
- (`/notes`) 体力总览中会显示后备开拓力。
- (`/accompany`) 新增提示：自动陪伴的角色也可以在 `/settings` 中从列表选择。

### Bug修复

- (`/accounts`) 修复了使用邮箱和密码登录时，完成人机验证后收不到验证邮件的问题。
- (`/profile`) 修复了显示尚无数据的新角色和光锥时报错的问题，并优化了缺少数据时《崩坏：星穹铁道》卡片的显示。
- 修复了部分语言下，星神★阿哈名称中的★等符号在卡片上显示为方框的问题。
- (`/gacha-log view`) 修复了在《原神》角色卡池抽到常驻角色时，若该角色曾在集录祈愿中登场，会被算作50/50胜利的问题。
- (`/gacha-log view`) 修复了《崩坏：星穹铁道》总结卡片的图片被拉伸的问题。
- (`/build genshin`) 修复了尚无配装的角色会报错，而非显示未找到提示的问题。
- (`/challenge`) 修复了查看较早的挑战记录时报错的问题。
- (`/challenge`) 修复了切换到没有数据的挑战后，点击增益按钮会报错的问题。
- (`/lb akasha`) 修复了从空白页翻页时报错的问题。
- (`/settings`) 修复了选中不支持的游戏账号时，打开旅行 Mimo 设置会报错的问题。
- (`/sponsor`) 在旅行 Mimo 福利说明中补充了原石。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.18.0...v1.19.0)。

## v1.18.0

### 新功能

- (`/diary`) 新增指令：可查看《原神》和《绝区零》的每月货币收入。
- (`/gacha-log view`) 新增总结卡片：展示最近抽到的5星及其图片、所用抽数和50/50结果，以及之前的5星、保底进度、统计数据和全球排名。
- (`/notes`) 有多个账号且未指定账号时，显示所有账号的体力总览。
- (`/characters zzz`) 新增「邦布」按钮，可查看你的邦布卡片。
- (`/profile`) 《原神》和《崩坏：星穹铁道》的角色卡片和队伍卡片新增副词条强化档次显示，《绝区零》的强化线条也改为相同样式。
- (`/profile`) 角色卡片下方可选择显示副词条明细，列出每个副词条在所有装备上的总值及强化次数。
- (`/profile`) 新增《原神》模板2和《绝区零》模板3、4的动态角色卡片。
- (`/profile`) 新增赞助者专属的动态队伍卡片，可在 `/card-settings` 新增的队伍卡片设置中开启。
- (`/card-settings`) 赞助者现在可上传GIF、动态WEBP和MP4，作为角色卡片和队伍卡片的动态角色图，并可调整缩放和位置。
- (`/settings`) 新增「显示UID」设置：开启后，指令结果中会显示完整UID，其他人查看你的账号时也一样；关闭后会隐藏部分UID。也可以在 `/profile` 和 `/challenge` 中切换。
- (`/profile`) 开启「显示UID」后，Hoyo Buddy角色卡片上会显示你的UID。
- (`/challenge genshin`) 深境螺旋和幻想真境剧诗卡片上会显示你的UID。
- (`/accompany`) 赞助者现在每个账号最多可自动陪伴10个角色。
- (`/reminders`) 新增《绝区零》随便观提醒：自动托管结束时，或手动模式下游历、制造或售卖处于空闲时通知你。
- (`/reminders`) 新增旅行 Mimo 任务提醒：每日重置前，提醒你还有无法自动完成的任务。
- (`/mimo`) 赞助者的旅行 Mimo 自动任务和自动购买改为每小时执行一次（免费用户：每4-5小时），自动购买还会在星琼、菲林和原石补货时第一时间买下。
- (`/settings`) 新增赞助者专属设置：开启自动购买时，自动抽奖会为货币类奖励预留积分。
- (`/redeem`) 新增《未定事件簿》支持。

### 功能优化

- (`/sponsor`) `/supporter` 更名为 `/sponsor`，并列出新增的动态图片和旅行 Mimo 福利，以及成为赞助者的方式。
- 非赞助者尝试使用赞助者福利时，会显示查看赞助者福利的按钮。
- (`/card-settings`) 可直接在添加图片的弹窗中上传自定义图片。`/upload` 指令已移除。
- (`/profile`) 副词条强化档次开关从各角色的卡片设置移至角色卡片界面，位于「显示UID」旁，对所有角色和游戏生效。之前为各角色单独设置的选项已重置。
- (`/challenge genshin`) 重新设计了幽境危战卡片，并新增浅色主题。
- (`/profile zzz`) 队伍卡片中的代理人图片现已居中。
- (`/notes`) 账号切换菜单支持分页。
- (`/gacha-log view`) 网页应用中的千星奇域物品名称会以你的语言显示，并附带图标。
- (`/about`) 列出团队成员、贡献者、赞助者和攻略作者；「更新日志」按钮更名为「发行说明」；始终以仅自己可见的方式回复。
- 移除 `/changelog` 指令。

### Bug修复

- (`/profile`) 修复了动态卡片背后会露出静态图片的问题。
- (`/profile`) 修复了部分动态卡片（如浮波柚叶的卡片）因文件过大而显示为静态卡片的问题。
- (`/profile zzz`) 所选皮肤没有卡片数据时改用默认皮肤；当前皮肤不在列表中时，皮肤选择器会选中「默认」。
- (`/profile zzz`) 修复了驱动盘上默认高亮的副属性与代理人属性不一致的问题。
- (`/profile genshin`) 修复了圣遗物和武器名称有时显示为数字的问题。
- (`/challenge hsr`) 修复了星启模式的虚构叙事卡片无法绘制，以及关卡名称中带有模式标签的问题。
- (`/gacha-log view`) 修复了《原神》武器卡池胜率被标为50/50而非75/25的问题。
- (`/mimo`) 修复了自动购买会跳过原石，且遇到无法购买的物品就停止的问题。
- (`/notes`) 修复了《崩坏3》实时便笺无法加载的问题。
- (`/notes`) 修复了查看其他用户的实时便笺时会显示私密账号的问题。
- (`/characters`) 修复了筛选面板打开时翻页会报错的问题。
- (`/build genshin`) 修复了角色有标题相同的配装时报错的问题。
- (`/settings`) 修复了选中米游社账号时打开陪伴设置会报错的问题。
- 修复了部分文档链接指向不存在页面的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.17.0...v1.18.0)。

## v1.17.0

### 新功能

- (`/supporter`) 新增指令：可查看赞助者福利及你的赞助者状态。
- (`/reminders`) 新增指令：在同一处管理所有提醒，包括实时便笺、刷本和网页活动提醒。
- (`/profile`) 新增赞助者专属的动态角色卡片：《绝区零》模板1、《崩坏：星穹铁道》模板1和2，以及《原神》模板1（使用七圣召唤的动态卡面）。
- (`/profile`) 新增角色皮肤选择器，适用于会绘制角色皮肤的模板。
- (`/card-settings`) 每个角色新增动态图片开关，默认开启。
- (`/card-settings`) 新增批量设置，可将当前角色的模板、深色主题和动态图片选项应用于所有角色。
- (`/settings`) 新增赞助者专属的自动导入抽卡记录功能，每6小时导入一次《原神》和《绝区零》的新抽卡记录。导入成功通知默认关闭。
- (`/exploration`) 新增挪德卡莱、至冬、风息山和空之神殿，并显示聚落等级。
- (`/profile zzz`) 新增菲欧妮和赛维里安的卡片数据。

### 功能优化

- 非赞助者现在最多可添加6个账号、每个角色5张自定义图片，每天可生成5张AI图片（每天00:00 UTC+8重置）。已有的账号和图片会保留。
- (`/settings`) 实时便笺提醒已移至 `/reminders`。
- (`/notes`) 将「设置」按钮改为「提醒」按钮，点击后打开该账号的实时便笺提醒。
- (`/profile zzz`) 选中生命值/攻击力/防御力副属性后，驱动盘上的固定值和百分比副属性都会高亮。
- `/profile`、`/notes`、`/challenge`、`/characters`、`/exploration` 等图片指令改用Discord新的Components V2布局显示。
- 生成的图片改为WEBP格式导出，不再使用PNG。

### Bug修复

- (`/profile`) 修复了重新绘制卡片后有时仍显示旧图片的问题。
- (`/profile hsr`) 修复了光锥和角色图标无法加载的问题。
- (`/accounts`) 修复了米游社账号无法重新发送手机验证码的问题。
- (`/settings`) 修复了「未找到账号」错误中列出的游戏不正确的问题。
- 修复了实时便笺提醒有时会停止运行、直到机器人重启才恢复的问题。
- 修复了自动任务私信通知有时延迟数小时才送达的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.24...v1.17.0)。

## v1.16.24

### 新功能

- (`/lunar-arcana`) 新增指令：可查看你的幻想真境剧诗「月谕圣牌」收藏，包含重复张数与单张浏览界面。米游社账号无法使用。
- (`/gacha-log import`) 《原神》的HoYoLAB账号现可一键导入祈愿记录，无需提供链接。
- (`/farm`) 新增至冬。
- (`/profile zzz`) 更新了《绝区零》3.2角色卡片数据。
- (`/profile zzz`) 新增「锋御」特性支持，锋御角色的卡片会显示撕裂伤害。
- (`/characters zzz`) 特性筛选新增「锋御」。
- (`/profile hsr`) 新增真珠的卡片数据。

### 功能优化

- (`/farm`) 将城市按钮改为下拉菜单。

### Bug修复

- (`/gacha-log import`) 修复了从不含稀有度数据的UIGF文件导入《绝区零》记录时，稀有度被保存为无效数值的问题。
- (`/profile zzz`) 修复了新代理人图片有时无法显示的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.23...v1.16.24)。

## v1.16.23

### 新功能

- (`/search hsr`) 新增敌人分类。
- (`/challenge hsr`) 混沌回忆、虚构叙事及末日幻影卡片新增星启模式。
- (`/challenge zzz`) 危局强袭战卡片新增困难模式。
- (`/gacha-log import`) 《绝区零》的HoYoLAB账号现可一键导入抽卡记录，无需提供链接。
- (`/mimo`) 新增积分历史记录查看。
- (`/accounts`) 显示所选账号各项自动任务的状态与最后执行时间。
- (`/profile zzz`) 新增Sigrid的卡片数据。

### 功能优化

- (`/search`) 拆分为 `/search genshin` 与 `/search hsr` 子指令，与 `/profile` 保持一致。
- (`/gacha-log import`) 导入时仅获取新记录，不再每次重新获取完整历史。
- (`/gacha-log view`) 自动更新常驻卡池物品列表，确保限定物品加入常驻池后50/50胜率统计依然准确。
- (`/challenge hsr`) 即使未通关星启关卡，也会显示星启队伍。
- (`/challenge genshin stygian`) 恢复敌人弱点与强度信息。
- (`/accompany`) 在角色界面中显示自动陪伴开关。
- (`/notes`) 移除《崩坏：星穹铁道》的委托栏位与委托提醒，因游戏中已不再有委托功能。
- 自动任务的私信通知若在排队期间被关闭设置，将不再发送，并在每条通知中显示操作发生的时间。
- 将最多10条自动任务通知合并为一条私信，并丢弃超过12小时的成功通知。

### Bug修复

- (`/gacha-log view`) 修复了《绝区零》S级角色在其自身UP卡池中抽出时被计为50/50失败的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.22...v1.16.23)。

## v1.16.22

### 新功能

- (`/accompany`) 新增指令：可查看HoYoLab陪伴角色、设置个人陪伴角色，开启自动签到。
- (`/settings`) 新增陪伴角色自动签到相关设置项。
- (`/profile genshin`) 新增原神Enka卡片风格。
- (`/profile hsr`) 更新了《崩坏：星穹铁道》角色卡片数据，包括姬子SP。
- (`/profile zzz`) 更新了《绝区零》角色卡片数据。
- (`/profile zzz`) 新增「流明」属性支持。
- (`/card-settings`) 新增了《原神》和《崩坏：星穹铁道》Enka样式卡片副词条强化档次展示开关。

### 功能优化

- (`/card-settings`) 重新设计了图片设置，统一并入卡片设置中；移除了 `/profile` 图片设置的独立按钮。
- (`/card-settings`) 在所有模板上支持自定义图片设置，若所选模板不支持，则会弹出警告。
- (`/card-settings`) 根据卡片所用立绘展示官方原画预览。
- (`/card-settings`) 因对应第三方接口已失效，自定义Pixiv图源支持已移除。
- (`/profile genshin`) 移除了hattvr卡片样式；原有配置迁移至Enka卡片样式。
- 优化《原神》《崩坏：星穹铁道》指令内角色名称自动补全的速度与准确度。

### Bug修复

- (`/profile`) 修复了参数传入旅行者时预选角色异常问题。
- (`/profile zzz`) 修复了音擎部分无副词条时报错的问题。
- (`/profile zzz`) 修复了维琳娜皮肤ID错误问题。
- (`/card-settings`) 修复了不同游戏角色ID冲突造成程序崩溃的问题。
- (`/card-settings`) 修复了图片选择器无法停留在当前图片分页的问题。
- (`/characters zzz`) 修复了当筛选阵营选项超过25个时崩溃的问题。
- (`/characters genshin`) 修复了筛选条件为空提交时报错的问题。
- (`/challenge`) 当期无数据时，正常展示历史记录。
- (`/challenge genshin`) 修复了部分榜单无数据时，深境螺旋伤害信息消失的问题。
- (`/events`) 修复了活动奖励稀有度未知时报错的问题。
- (`/search`) 修复了测试服物品名称自动补全异常的问题。
- 修复了文档链接打开语言不匹配的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.21...v1.16.22)。

## v1.16.21

### 新增功能

- (`/profile hsr`) 补充了《崩坏：星穹铁道》4.3版本角色卡片数据。
- (`/profile zzz`) 补充了《绝区零》3.0版本角色卡片的数据。
- (`/profile`) 新增了《崩坏：星穹铁道》和《绝区零》Enka样式的卡片。
- (`/profile zzz`) 新增了风属性适配支持。
- (`/characters zzz`) 展示音擎等级和技能等级。

### 优化内容

- (`/profile`) 缓存缩放图片，提升卡片渲染速度。
- (`/characters`) 缓存已渲染界面，切换页面更流畅。
- (`/events`) 对于没有活动日历的游戏，会显示一条明确的“功能暂不支持”提示信息。
- (`/notes`) 移动端推送通知时显示备忘提醒文字。

### 问题修复

- (`/challenge hsr`) 修复了末日幻影、忘却之庭、虚构叙事层数数据不全时程序报错的问题。
- (`/profile`) 修复了原神伤害加成默认词条误显示成风元素伤害加成的问题。
- (`/profile`) 修复了原神由于缺失属性、角色立绘数据而导致卡片渲染异常的问题。
- (`/profile zzz`) 修复了绝区零3.0角色卡片样式2图片错位的问题。
- (`/card-settings`) 修复了当配置《原神》旅行者时校验错误的问题。
- (`/search`)修复了当打开无语录/故事的对应角色页面报错的问题。
- (`/redeem`) 优化了对于兑换错误的处理逻辑。
- 修复了关闭通知设置不生效，导致自动兑换私信骚扰推送的问题。
- 当设置中未设置语言时，将会自动读取Discord客户端语言作为备选。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.20...v1.16.21)。

## v1.16.20

### 新功能

- (`/profile zzz`) 新增了《绝区零》2.8版本角色卡片的数据。
- (`/profile zzz`) 新增了星见 雅皮肤卡片的数据

### 改善

- (`/profile hsr`) 优化配装面板属性展示逻辑，包括欢愉伤害加成。

### Bug 修复

- (`/profile zzz`) 修复了《绝区零》新角色意象影画图片丢失的问题。
- (`/profile`) 保留传入角色参数的原有顺序。
- (`/gacha-log`) 抽卡物品丢失时会用占位符图片展示。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.19...v1.16.20)。

## v1.16.19

### 新功能

- (`/challenge hsr anomaly`) 现在可获取最新三期记录。
- (`/mimo`) 新增了对完成原神视频任务支持。
- (`/notes`) 新增了《云·绝区零》国际服打开游戏的按钮选项。
- (`/profile hsr`) 搜索开拓者时，由显示元素改为显示命途。

### 改善

- (`/profile`) 新增对《崩坏：星穹铁道》新角色的支持（开拓者：欢愉）
- (`/challenge zzz shiyu`) 在新版卡片布局中隐藏通关时间文本。

### Bug 修复

- (`/challenge hsr anomaly`) 修复了空白字符块的图标位置的问题。
- (`/profile zzz`) 修复了爱苪和南宫羽造型图片位置错误或丢失的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.18...v1.16.19)。

## v1.16.18

### 新功能

- (`/profile`) 新增对《绝区零》2.7版本和《崩坏：星穹铁道》4.1版本角色的支持。

### Bug修复

- (`/characters zzz`) 修复了角色过多时的性能问题。
- (`/events hsr`) 修复了下拉菜单时异相仲裁显示错误问题。
- (`/card-settings`) 修复了绝区零无效查询错误的问题。
- (`/notes`) 修复了在UI切换账号时的错误问题。
- (`/search`) 修复了在《崩坏：星穹铁道》查询书籍时的错误问题。
- (`/profile zzz`) 修复了爱苪图片在队伍卡片中显示不恰当的问题。
- (`/profile zzz`) 修复了潘引壶造型卡片数据丢失的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.17...v1.16.18)。

## v1.16.17a

### 优化

- “你知道吗？”提示信息更新 - 2026年4月1日

## v1.16.17

### 新功能

- (`/profile hsr`) 新增对崩坏：星穹铁道 4.0 新角色的支持，包括全新的欢愉命途。
- (`/challenge zzz shiyu`) 新增对式舆防卫战 v2 的支持。
- (`/profile zzz`) 新增 ZZZ 2.6 角色的卡片数据。

### 问题修复

- (`/challenge zzz shiyu`) 修复卡片渲染问题，并处理获取式舆防卫战数据时的错误。
- (`/characters hsr`) 修复命途角色数量缺失时筛选器崩溃的问题。
- (`/events zzz`) 修复武器对象解析错误。
- (`/profile hsr`) 修复顶尖配置排名百分比格式错误的问题。
- (`/notes`) 修复崩坏3缺少体力提醒间隔的问题。
- 修复 zh-CN 及其他语言的本地化换行问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.16...v1.16.17)。

## v1.16.16

### 新功能

- (`/profile zzz`) 新增 ZZZ 2.5 角色卡片数据，包括简·杜的皮肤。
- (`/profile hsr`) 新增对欢愉命途类型的初步支持。
- (`/gacha-log`) 新增对 ZZZ 新卡池类型的支持（仅官方导入）。
- (`/build zzz`) 在攻略概览中显示攻略作者和最后更新日期。

### 优化

- (`/build zzz`) 改善了攻略章节的间距和可读性。

### 问题修复

- (`/gacha-log upload`) 修复了 UIGF v4.1 导入无法正常工作的问题。
- (`/notes`) 允许将实时便笺通知时间设置为提前 0 小时（即恰好到时通知）。
- (`/mimo`) 禁用原神旅行 Mimo 的自动抽奖功能。
- (`/mimo`) 处理获取原神旅行 Mimo 任务时的 -510001 错误。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.15...v1.16.16)。

## v1.16.15

### 新功能

- (`/build zzz`) 新增显示绝区零角色面板的指令。
- (`/profile hsr`) 新增大丽花的卡片数据。
- (`/mimo`) 重新启用原神旅行 Mimo 支持。
- (`/mimo`) 新增对新的原神旅行 Mimo 任务类型的支持。
- 优化了字体检测以更好地处理阿拉伯语和其他非拉丁文字。

### 优化

- (`/profile hsr`) 优化了大丽花的卡片颜色。
- 实现零停机更新，机器人在代码更新期间将不会下线。

### 问题修复

- (`/profile genshin`) 修复转换 HoYoLAB 原神角色时的 KeyError 错误。
- (`/gacha-log view`) 修复崩坏：星穹铁道和绝区零抽卡记录中缺少物品图标的问题。
- (`/gacha-log view`) 修复小屏幕设备上的 UI 问题。
- 修复开关切换按钮未正确返回 `False` 的问题。
- 修复多个内部部署和调度问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.14...v1.16.15)。

## v1.16.14

### 新功能

- (`/profile`) 新增对绝区零新角色的支持。
- (`/exploration`) 添加新区域。
- (`/events`) 新增对绝区零的支持。

### 改善

- (`/characters`) 默认用等级为角色排序。
- (`/characters`) 在卡片背景添加了角色稀有度的微光标识。
- (`/about`) 对用户链接使用Discord协议URL。
- 新增了假设置按钮，引导用户去使用 `/settings` 命令。

### Bug 修复

- (`/challenge genshin`) 修复了幽境危战和幻想真境剧诗卡片文本溢出的问题。
- (`/challenge genshin theater`) 修复了当语言为越南语时，圣牌挑战不显示的问题。
- (`/challenge hsr anomaly`) 修复了季度名字的文本溢出问题。
- (`/settings`) 修复了旅行Mimo设置里不能选择账户的问题。
- (`/settings`) 修复了所有账户能访问通知设置的问题。
- (`/profile hsr`) 修复了构建卡片的跟踪位置。
- (`/profile hsr`) 修复了特定角色词条图标丢失的问题。
- (`/search`, `/profile zzz`) 修复了在自动补充时角色丢失问题，比如艾莲、「11号」。
- (`/settings`) 修复了当点击兑换通知开关时，设置错误更改的问题。
- (`/profile zzz`) 修复了丽娜的图像与队伍卡片中心不对齐的问题。
- 将UID掩码字符从“*”更改为“x”，以避免标记问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.13...v1.16.14)。

## v1.16.13

### 新功能

- (`/profile`) 新增了对《崩坏：星穹铁道》和《绝区零》新角色的支持。
- (`/challenge genshin theater`) 新增了对圣牌挑战的支持。
- (`/profile hsr`) 对HoYoLAB/米游社角色新增了光锥词条显示。
- (`/challenge hsr anomaly`) 新增了对异相仲裁的支持。
- (`/profile genshin`) 新增了对奇偶 • 男性和奇偶 • 女性的支持。
- (`/gacha-log`) 新增了对千星奇域抽卡记录的支持。
- (`/settings`) 改进了设置命令的UI界面。

### 改善

- (`/gacha-log view`) 改善了抽卡日志查看器的性能。
- 改善了自动签到、自动兑换、自动旅行Mimo任务的性能。
- 改善了机器人的整体性能。

### Bug 修复

由于太多，请参阅下方的更新日志。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.12...v1.16.13)。

## v1.16.12

注：该版本的原神旅行 Mimo 由于被 HoYoLab 移除而关闭。该功能在原神旅行 Mimo 回归后重新启用。

### 新功能

- (`/profile`) 新增对《绝区零》和《崩坏：星穹铁道》新角色的支持。
- (`/gacha-log import`) 使用我们的 [自製脚本](https://github.com/studiobutter/gacha-stuff) 导入抽卡日志。
- (`/challenge zzz shiyu`) 最快通关时长更替为总通关时长。
- (`/challenge genshin stygian`) 新增了敌人弱点和敌人优势的相关信息。
- 添加了对挪德卡莱的支持。

### 改善

- (`/profile`) 为 Enka Network 接口请求添加了更强的错误处理。
- (`/profile`) 为 Enka Network 角色配置接口请求添加了错误处理。
- (`/profile`) 为第三方卡片生成接口添加了错误处理。
- (`/accounts`) 解决了 Discord OAuth2 接口错误问题。
- (`/notes`) 在通知设置界面中添加了对不同输入的描述。
- 由于 Discord 的一个漏洞，WEBP 图片无法复制，因此我们现在将信息图表改为以 PNG 格式发送。

### Bug修复

- (`/gacha-log view`) 修复了自选常驻角色未被计入大保底的问题。
- (`/gacha-log view`) 修复了对于一些《绝区零》物品的错误稀有度问题。
- (`/search`) 修复了在自动补全中出现《绝区零》未公开角色的问题。
- (`/challenge zzz shiyu`) 解决了没有总通关时长的情况。
- (`/upload`) 修复了图片上传问题。
- (`/challenge genshin stygian`) 修复了一些敌人的文本溢出问题。
- (`/challenge zzz assault`) 修复了访问过去挑战的邦布图标的问题。
- (`/gacha-log view`) 解决了无效输入卡池问题。
- (`/challenge`) 修复了选择挑战期数下拉菜单长度超过25个时出错的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.11...v1.16.12)。

## v1.16.11

### 新功能

- (`/search`) 添加了冰开拓者。
- (`/accounts`) 为邮箱登录添加了设备标识符，便于在Hoyoverse账号中心查看到 Hoyo Buddy 的设备。

### Bug 修复

- (`/profile zzz`) 更新了enka.py以匹配新的API格式。
- (`/profile`) 修复了Enka结果始终以英文返回的问题。
- (`/exploration`) 修复了部族声望等级文本溢出的问题。
- 修复了en-GB语言环境的翻译问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.10...v1.16.11)。

## v1.16.10

### 新功能

- (`/profile hsr`) 支持新角色：海瑟音和刻律德菈。
- (`/gacha-log upload`) 当账号游戏记录与导入的游戏记录不一时，会显示错误了。

### 改进

- (`/gacha-log import`) 改善了导入性能。
- 缓存经常使用的数据，像设置和卡片设置，以优化性能。
- 模糊的UID位数从3位更改至5位。

### Bug修复

- (`/profile zzz`) 修复了生成队伍卡片时自定义图片丢失的问题。
- (`/profile zzz`) 修复了爱丽丝夏装数据丢失的问题。
- (`/profile zzz`) 修复了由自定义数据造成的错误。
- (`/profile zzz`) 修复了有时 Enka Network 配置不能展示的问题。
- (`/search`) 修复了在正常搜索自动补齐时的未公开内容显示的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.9...v1.16.10)。

## v1.16.9

### 新功能

- (`/profile zzz`) 添加了对Enka Network的支持。
- (`/about`) 为此命令添加了更多链接。
- 新增了`/changelog`、`/invite`、`/help`命令。
- 添加了简体中文和西班牙语的文档支持。
- 添加了可检查该机器人状态的[状态页](https://status.seria.moe/?catagory=Hoyo%20Buddy)。

### 改进

- (`/settings`) 此命令现在以短暂消息回应。

### Bug修复

- (`/accounts`) 修复了账号登录问题。
- (`/gacha-log manage`) 修复了绝区零导出时物品稀有度错误问题。
- (`/gacha-log view`) 修复了物品名字为“？？？”问题。
- (`/profile genshin`) 修复了当数据源为HoYoLab时玩家预览不显示的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.8...v1.16.9)。

## v1.16.8

### 新功能

- (`/challenge zzz shiyu`) 添加通关时间。
- (`/challenge hsr`) 隐藏快速通关。
- (`/challenge hsr`) 添加「显示 UID」选项。
- (`/gacha-log`) 支持星穹铁道联动卡池。
- (`/profile zzz`) 添加对新角色的支持：Alice 和 Yuzuha。
- (`/profile zzz`) 添加对代理人服装的支持。
- 机器人在代码更新期间不会再离线。

### 优化

- (`/profile hsr`) 改善样式 2 的文字位置。
- (`/events`) 改善亮色模式的色彩对比度。
- (`/gacha-log view`) 当更改卡池类型时更改网页应用程序链接。
- (`/search`) 星穹铁道角色故事现在以更清晰的方式显示。
- 通过更好的缓存改善图片生成性能。
- 保存图片为 webp 格式而非 png 以减少文件大小。

### 错误修复

- (`/redeem`) 修复小写兑换码未计算为已兑换的问题。
- (`/characters genshin`) 修复文字位置问题。
- (`/characters genshin`) 修复某些角色图片样式不同的问题。
- (`/profile hsr`) 修复样式 2 中光锥名称的字体问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.7...v1.16.8)。

## v1.16.7

### 新功能

- 新增阿拉伯语支持。
- (`/challenge genshin`) 新增「幽境危战」卡片生成。
- (`/profile zzz`) 为样式 4 的「闪能自动累积」新增缩写。

### 优化

- (`/accounts`) 获取帐号时显示一个页面。
- (`/accounts`) 更新米游社登录的 APK 文件 URL。
- (`/accounts`) 新增用于添加米游社帐号的 aaid 输入字段。
- 利用多个 CPU 核心加快图片生成速度。
- 图片中的文字位置更精确。

### 问题修复

- (`/profile zzz`) 修复仪玄在样式 1 中的图片位置。
- (`/profile zzz`) 修复样式 4 中「穿透值」数值未被翻译的问题。
- (`/search`) 停用深境螺旋分类。
- (`/search`) 修复驱动盘分类没有自动完成选项的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.6...v1.16.7)。

## v1.16.6

### 新功能

- (`/profile zzz`) 新增 ZZZ 2.0 新角色卡片数据。

- (`/profile zzz`) 新增对命破代理人和贯穿力数值的支持。

- (`/gacha-log import`) 处理 authkey 异常。

- 新增可关闭的周年庆公告。

### 优化

- (`/profile zzz`) 移除背景代理人名称中的空格。

### 问题修复

- (`/characters genshin`) 处理无属性角色的问题。

- (`/challenge genshin theater`) 处理无效角色 ID 的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.5...v1.16.6)。

## v1.16.5

### 新功能

- (`/profile hsr`) 新增 v3.3 新角色卡片数据。
- (`/profile hsr`) 新增对忆念命途角色使用 StarRailCard 模板的支持。
- (`/profile`) 处理 Enka Network API 请求超时错误。
- (`/search`) 启用「未发布内容」搜索分类。

### 问题修复

- (`/redeem`) 移除指令中的 'user' 参数。
- (`/mimo`) 移除自动 mimo 任务嵌入中的 UID 模糊处理。
- (`/upload`) 处理过大的图片文件。
- (`/search`) 修复角色和光锥属性计算公式错误的问题。
- (`/accounts`) 修复当用户拥有超过 25 个账户时「下一页」选项无法正常工作的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.4...v1.16.5)。

## v1.16.4

### 新功能

- (`/profile genshin`) 支持无元素旅行者。
- 添加印地语字体。

### 优化

- (`/profile`) 移除角色数据缓存。
- 为抽卡记录过滤器添加约束条件。

### 问题修复

- (`/events`) 修复无法找到卡池公告的问题。
- (`/challenge genshin theater`) 修复幻想真境剧诗数据不显示的问题。
- (`/profile`) 修复与 Enka Network 面板的兼容性问题。
- (`/mimo`) 修复米游社用户能够访问该命令的问题。
- (`/notes`) 进行实时便笺检查时忽略游戏维护错误。
- (`/lb view`) 移除崩坏3的成就排行榜。
- (`/farm reminder`) 修复物品名称显示为"..."的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.3...v1.16.4)。

## v1.16.3

### 新功能

- (`/profile zzz`) 新增薇薇安和雨果的卡片数据。
- 新增葡萄牙语 (巴西) 翻译。
- 新增日语翻译。

### 优化

- (`/profile zzz`) 调整了部分角色的图片位置。
- (`/profile zzz`) 改善了卡片模板的图片层级。

### 问题修复

- (`/notes`) 修复了质变仪通知无法正常运作的问题。
- (`/gacha-log upload`) 修复了某些 ZZZ 导入方法导致的错误物品稀有度。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.2...v1.16.3)。

## v1.16.2

### 新功能

- (`/profile hsr`) 新增遐蝶和那刻夏的卡片数据。

### 问题修复

- (`/profile zzz`) 修复波可娜的图片在卡片样式 2 中位置错误的问题。
- (`/build genshin`) 修复用户应用中圣遗物位置表情符号显示错误的问题。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.1...v1.16.2)。

## v1.16.1

### 新功能

- (`/gacha-log upload`) 新增对 [Starward 启动器](https://github.com/Scighost/Starward) 的绝区零部分导入抽卡记录的支持。
- (`/redeem`) 新增通知设置。
- (`/accounts`) 新增获取 aaid 的说明，方便用户添加米游社账号。
- 新增「隐藏 UI」按钮，适用于按钮数量较多的指令。

### 优化

- (`/search`) 移除「未发布内容」分类，详情请参见[这条消息](https://discord.com/channels/1000727526194298910/1042428379120545873/1346411349999357973)。
- (`/characters`) 允许在筛选器中不选择任何项目。
- 提升自动任务的性能。

### 问题修复

修复了多个问题，详情请查阅下方的更新日志。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.16.0...v1.16.1)。

## v1.16.0

### 新增功能

- (`/profile`) 在卡片设置中新增模板预览。  
- (`/profile`) 在卡片模板下拉菜单中显示自定义图片的可用性。  
- (`/notes`) 将《星穹铁道》开拓力上限提升至 300。  
- (`/notes`) 新增「打开游戏」按钮。  
- (`/search zzz`) 新增核心技能等级选择器。  
- (`/gacha-log import`) 导入祈愿记录时，对比输入的 UID 与当前账号的 UID。  
- 自动根据 Discord 客户端的语言设置新用户的语言。  

### 优化

- (`/redeem`) 改进用户体验，修复兑换已兑换礼包码时无响应的问题。  
- (`/gacha-log`) 设置账号参数为必填，避免混淆。  
- 为「缺少权限」和「消息被 AutoMod 阻止」的错误提供更明确的提示。  
- 简化账号设置过程中的提示文字。  

### 问题修复

修复了多个错误并进行了一些改进。  

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.15.7...v1.16.0)。

## v1.15.7

### 新增功能

- (`/web-events`) 新增命令来查看正在进行中的网页活动，并设置通知器以提醒您有新活动。  
- (`/notes`) 为《绝区零》（ZZZ）新增悬赏委托和 Ridu 每周点数通知器。  
- (`/about`) 新增更新日志按钮。  

### 优化

- (`/gacha-log view`) 修复缓存问题，提升祈愿记录页面的性能。  
- (`/about`) 移除最新 Git 变更的显示。  
- (`/mimo`) 在自动购买时，将旅行伙伴 Mimo 商店物品按照价格从高到低排序。  
- 改进其他语言的本地化。

### 问题修复

- (`/characters genshin`) 修复因无属性旅行者导致的 `KeyError` 问题。  
- (`/characters genshin`) 修复神里绫华天赋等级显示错误的问题。  
- (`/stats`) 修复 ZZZ 中「未找到记录卡片」的错误。  
- (`/build genshin`) 修复「没有可绘制的阻止列表」的错误。  
- (`/gacha-log view`) 修复错误的 50/50 胜率计算。  
- (`/gacha-log view`) 修复 Web 应用中的 422 验证错误。  
- (`/gacha-log view`) 处理无效的大小输入。  
- (`/gacha-log import`) 处理导入祈愿记录时的无效卡池类型问题。  
- (`/gacha-log import`) 修复 UIGF 导入功能。  
- (`/mimo`) 在发送通知前确认任务完成状态。  
- (`/mimo`) 在完成任务之间新增休眠间隔以避免触发限速。  
- (`/mimo`) 移除任务名称中的 HTML 标签。  
- (`/mimo`) 修复购买物品后的错误。  
- (`/profile`) 修复不同游戏的卡片设置混合的问题。  
- (`/profile genshin`) 修复队伍卡片中显示多余天赋的问题。  
- (`/profile genshin`) 修复与 Mavuika 相关的验证错误。  
- (`/search`) 修复 W-engine 精炼选择器未更新所选值的问题。  
- (`/notes`) 修复《崩坏3》中的验证错误。  
- (`/challenge zzz assault`) 修复增益图标未显示的问题。  

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.15.6...v1.15.7)。

## v1.15.6

### 新增功能

- (`/mimo`) 新增旅行 Mimo 对于原神的支持（活动在撰写时已经结束）。
- (`/mimo`) 新增自动抽奖功能。
- (`/challenge zzz`) 新增对于「危局强袭战」游戏模式的支持。
- (`/profile hsr`) 新增卡片样式 2。
- (`/notes`) 新增对于绝区零悬赏委托及丽都周记任务信息的显示。

### 优化

- (`/check-in`) 减少重复的签到 API 请求。

### 问题修复

- (`/mimo`) 修复当没有完成任何任务或获取任何积分时仍发送通知的问题。
- (`/mimo`) 修复有价值物品判断方式的问题。
- (`/mimo`) 处理 -510001 错误。
- (`/mimo`) 修复在星穹铁道中，有价值物品被误认为装饰品的问题。
- (`/mimo`) 当达到上限时禁用抽奖按钮。
- (`/challenge zzz`) 修复卡片中错误的邦布图片。
- (`/events`) 修复深渊进度错误的问题。
- (`/gacha-log view`) 修复错误的「距离上一稀有度的抽取次数」。
- 修复静态图片文件夹创建逻辑。

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.15.5...v1.15.6)。

## v1.15.5

### 新增功能

- (`/mimo`) 自动完成需要在帖子下留言的任务。  
- (`/mimo`) 自动完成需要关注主题的任务。  
- (`/mimo`) 新增抽奖功能。  
- (`/mimo`) 新增通知设置。  
- (`/profile zzz`) 新增图片设置，允许在构建卡中使用「Mindscape 3」的美术图。  
- (`/profile zzz`) 新增春政 (Harumasa) 和雅 (Miyabi) 卡片数据。  
- (`/search`) 在某些公会中隐藏「未发布内容」分类。  

### 优化

- (`/mimo`) 在某些任务中显示任务进度。  
- (`/mimo`) 在通知中显示已完成任务的名称。  
- (`/mimo`) 提升自动任务执行性能。  
- (`/challenge zzz shiyu`) 更新卡片布局。  
- (`/challenge zzz shiyu`) 避免重复抓取代理人数据。  
- 在错误嵌入的页脚显示 Discord 服务器邀请链接。  
- 在错误情况下解除项目加载状态。  
- 在切换按钮上新增开/关标签。  
- 改进代理 API 请求逻辑。  
- 改善自动任务的错误处理逻辑。  

### 问题修复

- (`/mimo`) 在兑换 Mimo 奖励礼包码后新增休眠间隔。  
- (`/mimo`) 修复任务清单中遗漏的任务。  
- (`/mimo`) 修复留言任务未被完成的问题。  
- (`/mimo`) 修复当没有完成任何任务时仍发送通知的问题。  
- (`/mimo`) 自动完成中仅显示 HoYoLAB 账号。  
- (`/mimo`) 修复自动任务中的 `QuerySetError` 问题。  
- (`/mimo`) 修复帖子留言未被删除的问题。  
- (`/mimo`) 处理旅行伙伴 Mimo 不可用于某些游戏的情况。  
- (`/profile zzz`) 修复副属性高亮未显示在卡片上的问题。  
- (`/profile zzz`) 修复代理人被误认为已缓存的问题。  
- (`/characters zzz`) 修复代理人总数显示错误的问题。  
- (`/gacha-log upload`) 修复 zzz.rng.moe 导入时的问题。  
- (`/redeem`) 修复 Miyoushe 账号出现在账号自动完成选项中的问题。  
- (`/build genshin`) 处理某些角色缺失使用率的情况。  
- (`/events`) 修复 HSR 未来卡池未显示为「尚未发布」的问题。  
- 适配新的 ZenlessData 键值。  
- 修复 Hakushin API 的相关问题。  
- 捕获 `dm_user` 方法中的一般异常情况。  

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.15.4...v1.15.5)。

## v1.15.4

### 新增功能

- (`/build genshin`) 显示角色队伍配置的相关信息。  
- (`/mimo`) 新增指令来管理旅行 Mimo。  

### 优化

- (`/build genshin`) 改善卡片设计。  
- (`/notes`) 使用事件日历 API 检查位面分裂事件。  

### 问题修复

- (`/build genshin`) 修复一些 UI 问题。  
- (`/events`) 修复导致指令无法使用的问题。  
- (`/gacha-log upload`) 修复使用 UIGF 数据时的 `ValidationError` 问题。  
- (`/gacha-log upload`) 修复 UIGF 版本低于 3.0 时的 `KeyError` 问题。  
- (`/search`) 修复重复的自动完成选项问题。  

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.15.3...v1.15.4)。

## v1.15.3

先前版本中的错误代码导致部分用户在登录时看到「请求次数过多」错误，请参阅[本文](/zh-cn/too-many-requests/) 以了解更多信息。

### 新增功能

- (`/profile zzz`) 新增选择器，可选择想要突出的副属性。  
- (`/profile hsr`) 新增 Fugue 和 Sunday 卡片数据。  

### 优化

- (`/redeem`) 使用礼包码本身掩盖兑换链接。  
- (`/challenge genshin theater`, `/challenge genshin abyss`) 在卡片中显示旅行者的元素属性。  
- (`/accounts`) 对「请求过多」错误显示自定义错误信息。  

### 问题修复

- 修复指令未被翻译为其他语言的问题。  
- 修复超时的弹窗未正确关闭的问题。  
- 修复 API 重试逻辑与错误处理逻辑。  
- 修复某些指令的 `ValueError` 问题。  
- 修复弹窗超时时间过短的问题。  
- 处理 Web 服务器重定向端点的 `KeyError` 问题。  
- (`/profile`) 处理从 Enka Network API 获取数据时的 `EnkaAPIError` 问题。  
- (`/profile`) 更优雅地处理 Enka Network API 网关超时错误。  
- (`/profile`) 修复生成 AI 图像时的 `BadRequestError` 问题。  
- (`/upload`) 修复上传图片时的 `BadRequestError` 问题。  

### 更新日志

在GitHub上查看[完整的更改列表](https://github.com/seriaati/hoyo-buddy/compare/v1.15.2...v1.15.3)。

## v1.15.2 及以下

先前版本的版本说明写在 [Discord 服务器](https://link.seria.moe/hb-dc) 内的 #更新 频道中。
