<p align="right">
  🇨🇳 简体中文 ｜ <a href="README_EN.md">🇺🇸 English</a>
</p>

<div align="center">

# 九神二号｜AHR9992

**比特币自我托管教育 · DIY 硬件钱包 · 开源社区**

### DON'T TRUST. VERIFY.

▶️ [**YouTube：九神二号**](https://youtube.com/@ahr9992) ｜ 𝕏 [**@arh9992**](https://x.com/arh9992) ｜ 🟠 [**Bitcoin Only**](#-我的比特币观点)

[关于我](#-关于我) · [为什么 DIY](#-为什么研究-diy-硬件钱包) · [视频教程](#-视频教程) · [多重签名](#-多重签名的优势) · [我的观点](#-我的比特币观点) · [交流合作](#-交流合作)

</div>

---

## 👋 关于我

我是一名独立创作者，用通俗的中文教程、真实的动手实践和安全研究，帮助更多人从“会使用钱包”走向“真正掌握自我托管”。

| 理解 | 动手 | 验证 | 实践 | 自主 |
|:---:|:---:|:---:|:---:|:---:|
| 密钥与签名原理 | 制作签名器 | 代码、固件、随机数 | 冷存储与多签 | 不依赖单一厂商 |

> **先理解，再验证，最后才托付资金。**

---

## 🔧 为什么研究 DIY 硬件钱包

| 理由 | 说明 |
|---|---|
| 💰 **价格便宜** | 用通用开发板、屏幕和摄像头组装，门槛低，也方便多备几台练习 |
| 🛠️ **自己掌握硬件** | 知道设备里有什么，可以自己刷固件、维修和替换，厂商停产影响小 |
| 🕶️ **隐私保护** | 买的是通用零件，不必向钱包厂商留下姓名、地址和购买记录 |
| 📦 **降低供应链风险** | 通用零件用途不明确，针对钱包提前植入的难度更高 |
| 🔍 **可验证** | 开源代码、固件签名、哈希、骰子熵都能亲手核对 |



### 我研究和关注的方案

| 项目 | 方向 |
|---|---|
| [SeedSigner](https://github.com/SeedSigner/seedsigner) | 开源、无状态的 DIY 签名器 |
| [Krux](https://github.com/selfcustody/krux) | 面向 DIY 设备的开源签名方案 - [九神二号设计的Krux界面](https://x.com/arh9992/status/2124795996320477678) |
| [Specter DIY](https://github.com/cryptoadvance/specter-diy) | DIY 硬件签名与多签实践 - [九神二号设计的Specter DIY界面](https://x.com/arh9992/status/2124457352053338286)|
| Bowser Wallet | 基于 ESP32 的低成本签名器探索 |
| Goldfish | 基于 RP2350 等开发板的签名器探索 |
| BlueWallet Offline | 离线 iPhone 二维码冷签名 |


---

## 🎬 视频教程

<table>
<tr>
<td align="center" width="33%"><a href="https://www.youtube.com/watch?v=8e2aqMfK5os"><img src="https://img.youtube.com/vi/8e2aqMfK5os/hqdefault.jpg" alt="DIY Blockstream Jade"><br><b>DIY Blockstream Jade</b></a></td>
<td align="center" width="33%"><a href="https://www.youtube.com/watch?v=wvh1GruJACg"><img src="https://img.youtube.com/vi/wvh1GruJACg/hqdefault.jpg" alt="DIY SeedSigner"><br><b>DIY SeedSigner</b></a></td>
<td align="center" width="33%"><a href="https://www.youtube.com/watch?v=AciSXdzOK5I"><img src="https://img.youtube.com/vi/AciSXdzOK5I/hqdefault.jpg" alt="DIY Krux"><br><b>DIY Krux Wallet</b></a></td>
</tr>
<tr>
<td align="center"><a href="https://www.youtube.com/watch?v=DPW9j0Qtq-g"><img src="https://img.youtube.com/vi/DPW9j0Qtq-g/hqdefault.jpg" alt="DIY Specter"><br><b>DIY Specter Wallet</b></a></td>
<td align="center"><a href="https://www.youtube.com/watch?v=gRWJnbsFoMw"><img src="https://img.youtube.com/vi/gRWJnbsFoMw/hqdefault.jpg" alt="iPhone 冷钱包"><br><b>iPhone + BlueWallet 冷钱包</b></a></td>
<td align="center"><a href="https://www.youtube.com/watch?v=Fh9PVVl_kwA"><img src="https://img.youtube.com/vi/Fh9PVVl_kwA/hqdefault.jpg" alt="多签冷存储"><br><b>多签冷存储</b></a></td>
</tr>
</table>

👉 更多内容见 [YouTube 频道](https://youtube.com/@ahr9992)

---

## 🔐 比特币多重签名的优势

以 **2-of-3** 为例：三把密钥中任意两把签名，才能动用资金。

```mermaid
flowchart LR
    A[密钥 A] --> S{任意 2 把签名}
    B[密钥 B] --> S
    C[密钥 C] --> S
    S --> T[交易生效]
```

- **消除单点故障**：一把密钥被盗，攻击者仍无法花钱。
- **容忍丢失**：丢一把密钥，用另外两把仍可取回资金。
- **分散供应链与固件风险**：使用三个不同品牌、不同代码库的设备。
- **分散地点**：异地保存，降低火灾、盗窃和胁迫风险。
- **便于继承**：可以提前规划家人如何取回资金。

⚠️ 除了密钥备份，**钱包描述符（descriptor）也必须备份**。存入资金前，先用空钱包做一次完整的恢复演练。

📋 [我的 2-of-3 比特币多签冷存储操作清单](https://github.com/ahr9992/Bitcoin-Multisig-Cold-Storage-Checklist)

<img src="https://raw.githubusercontent.com/ahr9992/Bitcoin-Multisig-Cold-Storage-Checklist/refs/heads/main/backup/%E5%A4%9A%E7%AD%BE%E5%86%B7%E5%AD%98%E5%82%A8%E6%B8%85%E5%8D%95%20900%C3%971273.png" alt="比特币多签名教程手册">

---
## 🟠 我的比特币观点

经常看到批评比特币的文章，以下是我的基本回应。欢迎讨论，也欢迎用事实反驳。

### 你如何理解比特币,取决于你的认知层次

一元认知-非黑即白 二元认知-看见利弊 多元-认知兼容矛盾 系统认知-洞察秩序

👉 [𝕏 看我的推文][x-renzhi]

### 1️⃣ AI 时代，比特币为什么一定会变得更加珍贵？

当智能和内容越来越廉价，可验证、不能随意增发的东西就越珍贵。

👉 [𝕏 看我的推文][x-value]

### 2️⃣ 代码不能消灭人性，但可以改变权力的边界。

分叉不是共识的终结，而是共识边界的一次重新划定。

👉 [𝕏 看我的推文][x-ponzi]

### 3️⃣ “比特币又死了”

要让比特币归零,全球所有节点要同时关机、永不重启,且所有人都对"坚硬的货币"失去兴趣

👉 [𝕏 看我的推文][x-volatility]

### 4️⃣ “如何系统地学习比特币”

比特币最迷人的地方：研究比特币的过程，本质上也是不断突破自己认知边界的过程。

👉 [𝕏 看我的推文][x-energy]

### 5️⃣ 付鹏懂宏观经济，但他真的理解比特币吗？

他理解比特币的价格，却未必理解比特币这项技术所创造的价值。 这是两件事

👉 [𝕏 看我的推文][x-crime]

### 6️⃣ 没有人天生就是 Bitcoiner

很多今天坚定相信比特币的人，曾经也不理解它，甚至公开嘲笑过它。

👉 [𝕏 看我的推文][x-quantum]

### 比特币是老登资产？

与其不断寻找下一个机会,不如先弄清楚,上一个机会为何能够走到今天

👉 [𝕏 看我的推文][x-oldmoney]



---

📝 [更多观点文章](https://github.com/ahr9992/Bitcoin-Multisig-Cold-Storage-Checklist/tree/main/opinion) ｜ 💬 [在 X 上和我讨论](https://x.com/arh9992)

<sub>个人观点，不构成投资建议。</sub>

<!-- ========== 链接区：只改这里 ========== -->
[x-renzhi]: https://x.com/arh9992/status/2132405169870491913

[x-value]: https://x.com/arh9992/status/2130479497271267758


[x-ponzi]: https://x.com/arh9992/status/2129418704408698991


[x-volatility]: https://x.com/arh9992/status/2123201510310072383


[x-energy]: https://x.com/arh9992/status/2123184145664987478


[x-crime]: https://github.com/ahr9992/Bitcoin-Multisig-Cold-Storage-Checklist/blob/main/opinion/fupeng-macro-economy.md


[x-quantum]: https://x.com/arh9992/status/2121898194401694025

[x-oldmoney]: https://x.com/arh9992/status/2130837799196913755

---

## 🐇 原创方法论：狡兔三窟比特币冷存储策略

**一套助记词，三个钱包，三种策略。**（作者：九神二号）

| 钱包角色 | 主要用途 | 策略 |
|---|---|:---:|
| 哨兵钱包 | 观察异常资金活动 | **预警** |
| 诱饵钱包 | 在胁迫场景中限制损失 | **止损** |
| 主力钱包 | 保存长期持有的主要资金 | **守护** |

通过 Passphrase 组合实现分层管理和风险隔离。实施前必须充分理解备份、恢复和操作风险：助记词一旦泄露，各钱包的安全就取决于 Passphrase 的强度。

🎬 **视频演示：** [用 OneKey 硬件钱包实操“狡兔三窟”](https://www.youtube.com/watch?v=3RZN2tA1CwU)

<img src="https://raw.githubusercontent.com/ahr9992/Bitcoin-Multisig-Cold-Storage-Checklist/refs/heads/main/backup/%E4%B8%AD%E6%96%87%E7%89%88%402x.png" alt="狡兔三窟比特币冷存储策略">

**自托管生命周期：** `Creation 安全生成` → `In Use 验证并签名` → `At Rest 备份与恢复演练`

把自托管看作一个完整生命周期：

1.  **Creation**：安全生成助记词、密钥与钱包。
2.  **In Use**：安全管理地址、验证交易并完成签名。
3.  **At Rest**：做好备份、恢复演练与长期保存。

### Don't Trust, Verify

-   硬件钱包是交易签名工具，不是比特币存放的地方。
-   开源不等于自动安全，代码和构建产物仍需验证。
-   安全芯片不等于整个钱包安全。
-   多签的价值在于合理分散风险，而不只是增加签名数量。
-   真正的自托管来自知识、工具和正确的操作流程。
---

## 📚 知识地图

<details>
<summary><b>基础知识</b></summary>

- 助记词、私钥、公钥与地址
- BIP39、BIP32、HD Wallet、Derivation Path
- Native SegWit、P2WSH、PSBT
- Passphrase 与隐藏钱包
- UTXO、Coin Control 与地址管理
</details>

<details>
<summary><b>冷存储与安全验证</b></summary>

- Sparrow Wallet 与 Watch-only Wallet
- 二维码、SD 卡、USB 签名流程
- SHA256、GPG 签名与软件完整性
- 设备真实性检查、Secure Element 与开源硬件的取舍
- 助记词备份、长期保存与继承
</details>

<details>
<summary><b>熵源与新兴议题</b></summary>

- 骰子生成助记词、BIP39 校验、硬件随机数测试
- Dark Skippy 等攻击研究
- AI 时代的签名器安全边界
- 量子计算与 Post-Quantum Bitcoin
</details>

<details>
<summary><b>开源生态</b></summary>

- [Sparrow Wallet](https://github.com/sparrowwallet/sparrow)：桌面钱包与多签协调
- [Faraday](https://faradayoffline.app/)：USB 启动的离线钱包
- [Custos OS](https://github.com/xmrstreetstore/custos-os)：面向隐私与自主控制的操作系统
- [BlueWallet](https://github.com/BlueWallet/BlueWallet)：移动钱包
</details>

---

## 🤝 交流合作

欢迎开源比特币项目、DIY 钱包开发者、安全研究者、硬件钱包团队和比特币教育组织交流合作。

**社区愿景：** 建设中文 Bitcoin DIY 社区，让更多人能自己制作签名器、参与开源，真正理解自我托管。

<div align="center">

**Not your keys, not your coins.**

九神二号｜AHR9992 · Bitcoin Only · Self-Custody · DIY · Open Source

</div>
