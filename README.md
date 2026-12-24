# 星野卡牌游戏 Pocket 简体中文汉化脚本（ホシポケ）

[简体中文](README.md) | [English](README_EN.md)

为《蔚蓝档案》同人网页卡牌游戏 **《ホシノカードゲーム ポケット》（Hoshino Card Game Pocket）** 制作的免费开源油猴（Tampermonkey）简体中文汉化与战斗外置翻译工具，针对手机端 Edge 浏览器与桌面端浏览器进行了专项适配。

> 原游戏地址：<https://mistelgoods.com/hoshipoke/>  
> 本工具使用 **Gemini Neon** 协助编写制作。

---

## 下载与一键安装

已安装油猴扩展（Tampermonkey / Violentmonkey / ScriptCat）后，点击下方链接即可一键安装或下载脚本：

- **一键安装 / 直接下载脚本**：[点击安装 hoshipoke-zh-cn.user.js](https://raw.githubusercontent.com/xiaomu114514/hoshipoke-zh-cn/main/hoshipoke-zh-cn.user.js)
- **查看脚本源码**：[hoshipoke-zh-cn.user.js](hoshipoke-zh-cn.user.js)

---

## 主要功能

1. **全界面与剧情汉化（零规则破坏）**
   - 完整覆盖主页、菜单、全部 6 章新手教程、角色战前/战后剧情、看板娘互动台词、任务列表、商店/开包、卡组编辑、试炼之塔、排位赛与房间对战、设置与回放界面。
   - 不修改底层 `window.CARD_DB` 与存档结构，确保卡牌判定、AI 逻辑与原版存档完全正常。
2. **战斗外置翻译框与放大看卡中文浮窗**
   - 战斗中长按任意卡牌放大查看时，上方自动弹出外置中文卡效浮窗（支持纪念大厅翻面同步）。
   - 右侧半透明「译」悬浮球与可拖动迷你播报条可随时展开外置翻译抽屉，支持：
     - **本局卡牌**：自动识别敌我战斗区、手牌、纪念大厅与休息室的所有亮出卡牌并展示完整中文效果。
     - **实时播报**：实时翻译当前操作提示、弹窗文本与战斗日志（可选附带日文原文对照）。
     - **全卡图鉴**：内置全部 63 张卡牌中文速查与搜索。
   - 支持在「汉」设置面板中关闭内嵌汉化，仅使用纯外置翻译框。
3. **统一简体中文字体**
   - 强制切换页面语言标识并覆盖原版日语圆体变量，消除中日汉字混排导致的粗细、字形不一致问题。
4. **手机 Edge 普通标签页直玩**
   - 自动绕过原站「添加到主屏幕（PWA）」的强制拦截，方便在手机 Edge 浏览器标签页中直接游玩并保持油猴扩展生效。
5. **内置中文规则速查表**
   - 弥补原版规则书图片内嵌日文无法改写的局限，随时在设置面板中查阅完整中文规则。

---

## 使用方法

### 手机端 Edge 浏览器（推荐）

1. 在手机上安装 **Microsoft Edge** 浏览器。
2. 打开 Edge 底部菜单 → **扩展** → 搜索并安装 **Tampermonkey（篡改猴）**。
3. 在手机 Edge 中点击上方 **[一键安装脚本链接](https://raw.githubusercontent.com/xiaomu114514/hoshipoke-zh-cn/main/hoshipoke-zh-cn.user.js)**，在弹出的油猴页面中点击 **安装**。
   - 若未自动弹出安装页，也可下载 `hoshipoke-zh-cn.user.js` 后，在 Tampermonkey 管理面板中选择「新建脚本」粘贴代码并保存，或通过「实用工具 → 从文件导入」。
4. 直接在手机 Edge 普通标签页访问 <https://mistelgoods.com/hoshipoke/> 即可自动跳过主屏幕拦截并以简体中文进入游戏。

### 电脑端浏览器（Edge / Chrome / Firefox）

1. 安装 **Tampermonkey（篡改猴）** 或 **Violentmonkey（暴力猴）** 扩展。
2. 点击 **[一键安装脚本链接](https://raw.githubusercontent.com/xiaomu114514/hoshipoke-zh-cn/main/hoshipoke-zh-cn.user.js)** 并确认安装。
3. 访问 <https://mistelgoods.com/hoshipoke/> 即可直接开始游戏。

### 界面控件说明

- **「汉」悬浮球**：打开汉化工具设置面板，可开关内嵌汉化、外置翻译框、迷你播报条、统一中文字体、PWA 拦截跳过，以及查看中文规则速查与「关于」信息。
- **「译」悬浮球**：一键打开战斗外置翻译框（本局卡牌 / 实时播报 / 全卡图鉴）。
- **战斗迷你播报条**：轻点即可展开外置翻译框，按住可拖动调整位置，点击右侧 `×` 可暂时隐藏。

> 注：由于本人更新频率不高，脚本可能无法第一时间与游戏最新版本保持同步，敬请谅解。

---

## 作者与联系方式

- **工具作者**：小木
- **哔哩哔哩（B站）**：[小木zy](https://space.bilibili.com/294903274)
- **X (Twitter)**：[@xiaomu_114514](https://x.com/xiaomu_114514)
- **GitHub**：[xiaomu114514](https://github.com/xiaomu114514)
- **开发说明**：本工具使用 **Gemini Neon** 协助编写制作。

---

## 致谢与免责声明

### 致谢

衷心感谢制作社团 **CLOCKDRAW** 与原作者 **みすてる（[@kenzenmistelsub](https://x.com/kenzenmistelsub)）** 制作了《ホシノカードゲーム ポケット》这款极具创意与诚意的《蔚蓝档案》二次创作卡牌游戏！请大家支持原作者的创作。

### 免责声明

1. 本项目仅为玩家自制的非官方免费开源汉化辅助脚本，与《蔚蓝档案（Blue Archive）》官方、制作社团 **CLOCKDRAW** 及游戏原作者 **[@kenzenmistelsub](https://x.com/kenzenmistelsub)** 无任何隶属、授权或合作关系。
2. 本项目仓库仅包含开源翻译脚本与说明文档，**不包含也不分发任何原游戏本体代码、美术插画或音频素材**。游戏相关版权均归原权利人所有。
3. 本工具仅作用于浏览器前端展示层，不修改游戏核心战斗逻辑与存档格式，不包含任何作弊、破解或自动化对战功能，亦不收集任何用户个人信息。
4. 本工具完全免费开源（MIT 协议），**严禁任何形式的倒卖、付费分发或商业用途**；因使用本工具所产生的任何风险均由使用者自行承担。
5. **下架与删除联系**：如果游戏原作者 **[@kenzenmistelsub](https://x.com/kenzenmistelsub)**、**CLOCKDRAW** 或任何相关权利人认为本工具存在不妥之处或希望停止分发，请随时通过上方 **[B站（小木zy）](https://space.bilibili.com/294903274)**、**[X（@xiaomu_114514）](https://x.com/xiaomu_114514)** 或提交 **GitHub Issue** 联系我，我将在收到并核实后的第一时间删除仓库与相关脚本文件。
