# Qianyou Mahjong · 黔友捉鸡

**Guiyang rules · 2–4 players · Offline practice and private rooms**

I built a version of Guiyang’s *Zhuoji* mahjong that lets players check where every point went. A single discard can give two players a win, and the same tile can count differently depending on who played it. The game keeps a record of each transfer so players can work through a surprising result together.

![Offline practice table with three computer opponents and a hand of fourteen tiles](offline.png)

*A practice round against three bots. Drag a tile up to discard it or pull it back to cancel. Three synthetic voices call the tiles in the Guiyang dialect, with 45 clips per voice.*

## How one round adds up

The four players finished this round at **−6, +22, −54 and +38**. Open the round details and the first two rows explain 50 of the 54 points lost by the third player. Two players won on the same discard and each received 25 points.

| Round totals | Itemized score sheet |
| --- | --- |
| [![Four players and their scores](settled.png)](settled.png) | [![Each row shows who gave points, who received them, the rule and the amount](bill.png)](bill.png) |

## Testing the rules

The JavaScript rules engine runs in offline practice and in a Node.js room server. A local run of five test suites passed **59 tests**, including a simulation of **384 rounds across 96 rule combinations**.

- After every move, the simulation accounts for all 108 tiles, four copies of each kind.
- At the end of a round, it rebuilds each player's score from the individual transfers and checks that the table totals zero.
- A separate test checks that players can only see their own hands and that the server rejects moves out of turn.

This is a showcase of a local build. The game uses points only. The screenshots come from offline practice.

---

## 中文介绍

我把贵阳捉鸡麻将做成了一个能单机练习、也能和朋友开房玩的小游戏，支持两到四人，只记积分。三套贵阳话合成语音各有 45 句，拖动出牌时，手指往回拉就能取消。

我最想解决的是牌友在一局结束后常问的那句话，**“这几分是怎么算的？”** 比如上图里，黔灵一局扣了 54 分。点开明细，前两笔就能看出，一张牌让南明和花溪同时胡牌，黔灵各付了 25 分。点开图片可以放大查看每一笔的来由。

这次本地运行的 59 项测试全部通过。其中一项让电脑按 96 种设置共打了 384 局，每一步都检查 108 张牌是否齐全，结束后再用明细重算每个人的得分，核对全桌得分相加是否为零。
