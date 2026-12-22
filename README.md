# 日蚀 · PrismNile VIII

[0-0Nm](https://github.com/0-0Nm) 的非官方激光策略棋兴趣改版 Demo。制作模型标注：GPT 6.3 Astra。

## 本地游玩

[下载单文件 HTML](https://raw.githubusercontent.com/0-0Nm/PrismNile/main/index.html)（如果看到源码，请另存为 `PrismNile.html`），使用近期 Chrome 打开。无需安装依赖。两人同屏，银方先行。点棋子再点亮格移动；长按并松手后选扇面转向；点己方发光的发射器结束本手。可在设置里调节长按时间、扇面及镜头。

## 对局

- 10×8 棋盘，五个参考布局、自由布局与可选的自定义分光玩法。照片转录的初始位置和方向仍需校对，不保证与商业版完全一致。
- 读秒、加秒与包干。计时时设置面板及后台不暂停。练习局可预览和撤回。
- 本地文件的存储行为因浏览器而异。重要布局、对局与偏好请分别导出 JSON。备份默认不上传。
- Canvas 2D 几何投影，桌面与手机自适应。不同主题采用程序绘制的棋子、盘纹与过场。设置可直接切换阵型、语言和计时规则，不依赖系统下拉弹窗。

## 验证与致谢

推送到 main 后，GitHub Actions 检查单文件脚本语法、浏览器首屏、设置和棋盘标记，打包 HTML 供下载。没有 Android 构建步骤。

玩法参考 Khet 与 ThinkFun Laser Chess。非商业版官方产品，无官方背书。[原作 Steam 页面](https://store.steampowered.com/app/312720/)。
