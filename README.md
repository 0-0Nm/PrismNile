# 日蚀 · PrismNile 60（LX）

**简体中文** · [English](./README_EN.md)

<p align="center"><a href="./media/zh/poster.jpg"><img src="./media/zh/banner.jpg" width="100%" alt="日蚀 · 一镜之转，胜负易主。点击查看完整海报"></a></p>

**[下载 Android 版（APK）](https://github.com/0-0Nm/PrismNile/releases/download/v60/PrismNile-60.apk) · [下载单文件网页版（HTML）](https://github.com/0-0Nm/PrismNile/releases/download/v60/PrismNile-60.html)**

[0-0Nm](https://github.com/0-0Nm) 制作的激光棋与光学解谜游戏。转动一面镜子，既可能把光引向对方的王，也可能让自己的防线露出缺口。

网页版如果显示源码，请另存为 `PrismNile-60.html`，用新版 Chrome 打开。两版都支持中英文。单人和同屏玩法可离线使用，远程对弈需要联网。

## 从哪里开始？

通过 **设置 → 模式** 切换玩法。

**王权对弈**：在 10×8 棋盘上与 AI、身边的朋友或远方的对手交锋。初次上手可以从五套官方阵型中选一套，先观察光路，再决定移动、转镜还是发射。正式计时对局切到后台仍会走钟。

<img src="./media/mirrors.jpg" width="620" alt="从左到右：单面镜、双面镜、分光晶。">

从左到右：**单面镜**用亮面反射，背面被击中就出局；**双面镜**两面都能反射；开启可选扩展后，**分光晶**让一束光直穿，另一束转向。

### 先试一题：只转一面镜子

光从左下角向右出发。红线是现在的光路，右上角的金星是目标。你会把 **A** 还是 **B** 转 90°？

<img src="./media/puzzle.jpg" width="520" alt="光线先向右再向上，到 A 后向右，在 B 处向下。金星就在 B 的正上方。">

<details>
<summary>揭晓答案，看看光会怎么走</summary>

**转动 B。** A 已经把光送到了正确的一列。把 B 从 `＼` 转成 `／`，光就会折向上方的金星。

<img src="./media/answer.jpg" width="520" alt="B 旋转后，青色光束转向上方，点亮金星。">

</details>

**光路挑战**：从经典转向 60 关开始，再试试放置进阶 120 关和最优解 120 题。部分关卡共用地图，但目标不同。最优解看的是最终部署了多少枚托盘镜子。

**关卡工坊**：在 4×4 至 10×8 的棋盘上布置光源、镜子、检查门和目标，试玩后可用 JSON 分享。长按「验证」可开启或关闭超算。搜索有时间限制，没找到解不代表无解。

## 复盘与创作

在王庭档案中回看棋谱、收藏对局或查看战绩。荣誉陈列按系列展示已获得的最高等级，完整进度保留在荣誉殿堂。想研究新开局，可以自定义布局，用评鉴比较调整前后的变化。评分仅供参考，不等于已证明的必胜结论。

游戏里还藏了一个彩蛋。

## 把日蚀装进口袋

四联八面，正面讲第一局怎么下，翻过来看光路题、关卡工坊和棋谱复盘。**点折页图即可阅读八页 PDF。**

<p align="center"><a href="./media/zh/guide.pdf"><img src="./media/zh/fold.jpg" width="640" alt="日蚀四联风琴折页，正反面预览"></a></p>

[海报大图](./media/zh/poster.jpg) · [正面展开](./media/zh/front.jpg) · [背面展开](./media/zh/reverse.jpg) · [八页 PDF](./media/zh/guide.pdf) · [双语交互折页](./media/PrismNile-Guide.html)

交互版：在文件页选择 **Download raw file**，保存后用浏览器打开。左右滑动翻页，点「风琴展开」查看整面，点任一格返回单页。

## 联机与存档

- 只邀请可信的人，不要转发邀请，开局前请双方核对校验码。联机可能使用公共中继，请注意隐私和连接稳定性。
- Android 版与网页版不自动共享存档。升级前请导出重要棋谱、布局、设置和工坊作品，不要卸载旧版或清除应用数据。
- 浏览器可能按文件路径隔离存储。更换文件名、路径或浏览器前请保留旧文件。单项导出不等同于完整存档备份。

在 **设置 → 关于 → 本机账号与记录** 中可以管理本地数据。清除前请先导出要保留的内容。

## 关于日蚀

| 项目 | 说明 |
| --- | --- |
| 制作者 | [0-0Nm](https://github.com/0-0Nm) · [项目仓库](https://github.com/0-0Nm/PrismNile) |
| 版本 | 日蚀 · NILE LX（60） · 兴趣改版 Demo |
| 制作模型（游戏内署名） | GPT 6.3 Astra |
| 画面与声音 | Canvas 2D 几何投影、程序绘制的棋子、本地合成音频 |

### 特别赞助 · 智纽 API 平台

《日蚀》本来只是我出于兴趣做的游戏，没想到智纽的老板帮我报销了 **88.8 元**开发费用。谢谢这份意外的支持！

[了解智纽 API 中转站（官网直达，不含 aff）](https://ai.apizn.com/) · [通过我的邀请链接注册（含 aff）](https://ai.apizn.com/sign-up?aff=gsVo)

想了解平台，直接逛官网就好。愿意支持我的话，也可以用邀请链接注册，我可能会获得推荐奖励。游玩《日蚀》无需注册智纽。

### 原作与致谢

激光象棋设计致谢 **FACTOR 10 Design、Luke 与 Michael**。对弈玩法的灵感来自 Innovention Toys 的 *Khet: The Laser Game* 和 ThinkFun 的 *Laser Chess*，光路解谜参考了 *Laser Maze*。

棋盘布局参考中文说明书，部分棋子位置与镜面朝向仍待核对。分光规则是本作的自定义变体。日蚀是非官方独立习作，未获原作官方背书。

电子版 *Khet 2.0* 由 BlueLine Games 开发。Steam 商店：[Khet 2.0](https://store.steampowered.com/app/312720/) · [Eye of Horus 扩展](https://store.steampowered.com/app/327610/)

### 本机 AI 如何思考？

制作模型是创作工具的署名。与你下棋的是在设备上运行的局面搜索程序，不是对话模型。

- **对弈**：按规则追踪光路，判断哪些棋子会出局、是否命中王，再结合剩余子力与威胁比较走法。难度影响搜索预算，棋风改变取舍。
- **研究**：在限定时间内筛选候选走法，逐层加深搜索，用 Alpha–Beta 剪枝跳过不会改变当前选择的分支。上帝模式按变体规则核查应手。
- **怎样读评分**：评分不是胜率。短程搜索没找到强杀，不代表更深处没有必杀。

### 研究资料与延伸阅读

以下是开发讨论中参考的资料与延伸阅读。列出文献不代表使用了作者的代码或模型权重。

1. Nijssen — [Using Intelligent Search Techniques to Play the Game Khet](https://dke.maastrichtuniversity.nl/pim.nijssen/pub/msc.pdf)（PDF）
2. Nijssen 与 Uiterwijk，BNAIC 2009 — [Khet 博弈搜索研究](https://dke.maastrichtuniversity.nl/pim.nijssen/pub/bnaic09.pdf)（PDF）
3. Khet · Alpha–Beta — *Alpha beta based Khet agents and their optimizations*
4. MIT · Leiserchess — 激光棋规则与引擎设计项目
5. RulesPal — [Laser Chess · Rulebook](https://www.rulespal.com/laser-chess/rulebook)

## 60 版文件校验（SHA-256）

```text
bdd92dfc6c9bfc03cb4cd75e3a708ccb3d0b87a3a13316449f2477ddea63107a  PrismNile-60.apk
f1c7d68f3db026793956e6d16e63bc61f6e861e2f1a074e8438f2d27510911b0  PrismNile-60.html
```
