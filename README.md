<p align="center"><img src="assets/logo.png" alt="观象排盘" width="92"></p>
<h1 align="center">观象排盘 · GuanXiang</h1>
<p align="center"><strong>一款简洁、轻量、美观的八字排盘软件。</strong></p>
<p align="center">由忆诚负责产品设计与命理规则校订，由GPT-6.3 Astra包揽技术工作。</p>
<p align="center">
  <a href="https://github.com/yichengworks/guanxiang/releases/latest"><img alt="最新正式版" src="https://img.shields.io/github/v/release/yichengworks/guanxiang?label=%E6%9C%80%E6%96%B0%E6%AD%A3%E5%BC%8F%E7%89%88&amp;color=ff8975&amp;labelColor=30343b"></a>
  <a href="https://github.com/yichengworks/guanxiang/releases"><img alt="累计下载" src="https://img.shields.io/github/downloads/yichengworks/guanxiang/total?label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&amp;color=56bcab&amp;labelColor=30343b"></a>
</p>
<p align="center"><code>网页版 · 电脑 / 手机</code>　<code>Windows x64 · 离线免安装</code></p>
<p align="center"><a href="https://guanxiang-web.pages.dev/chart"><strong>在线排盘</strong></a>　·　<a href="https://github.com/yichengworks/guanxiang/releases/latest"><strong>下载 Windows 版</strong></a>　·　<a href="#网页版高级排盘进展">高级排盘进展</a>　·　<a href="#软件预览">软件预览</a>　·　<a href="#支持作者">支持作者</a></p>

## 观象排盘网页版

电脑和手机打开同一个网址就能排盘，免安装、免注册。手机上可以在「命盘」「大运流年」「研究干支关系」之间切换。

**[开始排盘](https://guanxiang-web.pages.dev/chart)**　·　[访问网页版首页](https://guanxiang-web.pages.dev/)

命例保存在当前浏览器中，设备之间不会自动同步。换设备或清除网站数据前，请先备份。

## 网页版高级排盘进展

**首批三项功能已进入小范围内测，电脑和手机均可使用，暂未向公众开放。** [标准排盘](https://guanxiang-web.pages.dev/chart)将永久免费，现有功能全部保留。

一个变化从哪里来？换一步大运、换一个流年，它还在不在？现在可以在同一张命盘上切换「原局」「原局＋大运」「原局＋大运＋流年」，对照查看变化和来源。

| 功能 | 可以看到什么 |
| --- | --- |
| **虚邀夹拱** | 暗字按原局、大运、流年分层排列。沿着连线可以找到相关干支，悬停时其余干支会变暗。 |
| **奇格异格** | 已整理并复核 25 个格局。命盘上用箭头标出关联位置，部分格局附有《兰台妙选》原文，方便对照研读。 |
| **纳音变化** | 用箭头展示纳音变化的起点和去向。多处出现相同结果时，合并展示并分别标注来源。 |

### 高级排盘 · 手机网页预览

| 虚邀夹拱 | 奇格异格 | 纳音变化 |
| :---: | :---: | :---: |
| ![虚邀夹拱示例，天干上方显示在天成象，地支下方分层显示暗字](assets/beta-branches.png) | ![奇格异格示例，两个箭头共用起点，结果下方标有大运和流年](assets/beta-patterns.png) | ![纳音变化示例，箭头两侧列出纳音名称和来源柱](assets/beta-nayin.png) |

以上为开发期间的示例命盘，点击图片可查看大图。中图的「属相变化」现已更名为「奇格异格」。

接下来会继续核对命例，完善提示文字和手机端的显示细节。高级排盘正式开放的时间及使用方式将另行公布。

**数据说明**　网页版标准排盘在浏览器本地计算。使用高级功能时，浏览器会将计算所需的干支及显示范围编号发送至服务器。命例库仍保存在当前浏览器中。

## 软件预览

以下四张图均为生成时的即时盘，时间采用北京时间。Windows 图片由 0.8.1 正式版的预览程序生成，字体显示可能与实机略有差异。

### Windows 0.8.1 · 深色

![Windows 0.8.1 深色即时盘](assets/dark.png)

### Windows 0.8.1 · 银灰

![Windows 0.8.1 银灰即时盘](assets/silver.png)

### 网页版 · 电脑

![电脑版网页即时盘，左侧为命盘，右侧为大运、流年和流月](assets/web-desktop.png)

### 网页版 · 手机

<p align="center">
  <img src="assets/web-mobile.png" width="360" alt="手机版网页即时盘，顶部可切换命盘、大运流年和干支关系">
</p>

## Windows 0.8.1 更新

- 出生时分可用滚动列表或钟表选择，也可以用鼠标滚轮微调。
- 出生地改为三列，每页从 16 个地区增加到 24 个。
- 调整深色主题，统一「快速定位到今年」与「研究干支关系」的配色，定位按钮文字始终加粗。
- 减少选择时间时重复进行的农历和真太阳时计算。

## 写在前面

2026 年 12 月 13 日，我萌生了一个想法。作为一名八字命理研习者，何不试着做一款自己用得顺手的排盘软件？

从字体、配色到按钮的位置，我反复推敲了许多细节。看到脑海中的想法一个个变成可以亲手操作的界面，至今仍然让我着迷。

**大道至简。** 我希望观象排盘打开就能用，查阅时一目了然，长期使用也觉得舒服。标准排盘没有广告，无需注册，出生信息与排盘计算都在本地处理。

## Windows 版功能介绍

### 排盘功能

- 支持阳历、农历与四柱三种输入方式
- 逐字选择天干地支，或直接粘贴八字，反查可能的出生日期与时段
- 根据五虎遁、五鼠遁等规则，将不符合条件的选项置灰
- 出生地区选择与真太阳时换算
- 即时排盘
- 大运、流年、流月联动
- 快速定位至当年流年

### 命理信息

- 天干地支与十神
- 藏干及藏干十神
- 十二长生与自坐十二长生
- 旬空与纳音
- 神煞及其起查依据，支持悬停查阅、点击固定
- 虚岁、起运时间、大运顺逆及起运规则
- 出生时刻距前后两个节气的时长
- 岁建十二神

### 干支关系可视化

点击命盘下方的「研究干支关系」，即可查看原局中的全部关系。想了解某一年的变化，可以依次加入大运和流年，观察新出现的连线。

- **地支**　六冲、六合、三合、三会
- **天干**　五合、相冲
- **交互**　按关系类型筛选，悬停查看关联干支，点击干支或右侧条目固定高亮，也可以重播连线动画

仅展示完整组合，不判断是否合化。

### 命例管理

- 排盘时可选择将当前命盘保存到本地命例库
- 按姓名或笔记内容搜索命例，支持分组与收藏
- 选中命例即可预览四柱、编辑资料、记录纯文本笔记
- 误删的命例可从回收站恢复
- 自定义数据存储目录，支持备份命例与读取备份

## Windows 版下载与使用

**[前往最新正式版 · Windows x64](https://github.com/yichengworks/guanxiang/releases/latest)**

1. 在发布页下方的 **Assets** 中下载 `Guanxiang-0.8.1-Windows-x64.zip`。GitHub 自动生成的两个 `Source code` 压缩包不含客户端。
2. 解压到本地文件夹，双击 `Guanxiang.exe` 即可运行。

已有命例的用户，建议更新前先在命例库中备份数据。

## 关于收费

Windows 0.8.1 免费提供，网页版标准排盘永久免费。

网页版高级排盘计划作为会员增值功能，具体方案尚未确定。

感谢每一位愿意尝试使用观象排盘的朋友。

## 关于源码

现阶段仅提供编译完成的软件供大家下载使用，源代码暂不公开。

## 关于作者

**忆诚**

一名八字命理研习者，也是观象排盘的创作者。

- [哔哩哔哩](https://space.bilibili.com/419765623)
- 抖音：忆诚
- 命理咨询微信：`ec7479`（添加时请备注来意）

## 支持作者

如果观象排盘对你有帮助，欢迎分享给身边的同好，或自愿赞助项目。感谢你的支持。

<p align="center">
  <img src="assets/wechat.jpg" width="220" alt="微信赞助">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/alipay.jpg" width="147" alt="支付宝赞助">
</p>

<p align="center">
  <sub>微信 / 支付宝扫码赞助 · 金额随意</sub>
</p>
## 特别说明

本软件仅供传统文化研究与学习交流使用。

由于不同命理流派在部分排法及取用规则上存在差异，请使用者结合自身所学进行判断。

---

<p align="center"><strong>观象以察理，执简以御繁。</strong></p>
<p align="center">忆诚 · 2026 年 12 月</p>
