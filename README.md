```{=html}
<p align="right">
```
🇨🇳 简体中文 ｜ `<a href="README_EN.md">`{=html}🇺🇸 English`</a>`{=html}
```{=html}
</p>
```
# 九神二号｜AHR9992

### 比特币自我托管教育 · DIY 硬件钱包 · 开源社区

**DON'T TRUST. VERIFY.**

我是一名专注于比特币自我托管教育、DIY
硬件签名器实践与开源社区建设的独立创作者。

我希望通过通俗易懂的中文教程、真实的动手实践和安全研究，帮助更多人理解比特币自托管，学会制作、验证和使用自己的签名设备。

**Bitcoin Only. No Altcoins.**

> 真正的自我托管，不是把信任交给某个品牌，而是理解工具、验证过程，并对自己的密钥负责。

-   YouTube：[九神二号](https://youtube.com/@ahr9992)
-   X：[@arh9992](https://x.com/arh9992)
-   GitHub：[AHR9992](https://github.com/)

------------------------------------------------------------------------

## 我的使命

让更多普通人从"会使用钱包"，走向"真正理解并掌握自我托管"。

我关注的不只是某一款硬件钱包，而是从密钥生成、交易签名到备份恢复的完整过程：

-   **理解**：弄清助记词、私钥、公钥、地址和交易签名的原理。
-   **动手**：亲自制作和使用 DIY Bitcoin Hardware Wallet。
-   **验证**：检查开源代码、固件、签名、哈希和随机数质量。
-   **实践**：掌握冷存储、离线签名和多重签名。
-   **自主**：建立不依赖单一厂商或单一设备的自托管能力。

**先理解，再验证，最后才托付资金。**

## DIY 比特币硬件钱包

持续研究、测试和介绍开源、低成本、可验证的比特币硬件签名器。

  --------------------------------------------------------------------------------------------
  项目                                                     关注方向
  -------------------------------------------------------- -----------------------------------
  [SeedSigner](https://github.com/SeedSigner/seedsigner)   开源、无状态的 DIY 比特币签名器

  [Krux](https://github.com/selfcustody/krux)              面向 DIY 设备的开源比特币签名方案

  [Specter                                                 DIY 硬件签名与多签实践
  DIY](https://github.com/cryptoadvance/specter-diy)       

  Bowser Wallet                                            基于 ESP32 的低成本 DIY 签名器探索

  Goldfish                                                 基于 RP2350 等开发板的 DIY
                                                           签名器探索

  OneKey                                                   BTC-only
                                                           固件、设备验证与多签兼容性实践

  BlueWallet Offline                                       使用离线 iPhone 进行二维码冷签名
  --------------------------------------------------------------------------------------------

我的实践重点：

-   Open Source First
-   Bitcoin Only
-   Air-gapped Signing
-   独立熵源与助记词生成
-   固件、软件与设备真实性验证
-   低成本、可复现的 DIY 实践

> 以上包含我研究、测试、制作教程或持续关注的项目，并不意味着这些项目均由我开发或维护。

## 比特币自我托管教育

通过从入门到进阶的教程，帮助用户建立完整的 Bitcoin Self-Custody
知识体系。

### 基础知识

-   助记词、私钥、公钥与比特币地址
-   BIP39、BIP32 与 HD Wallet
-   Derivation Path 与地址类型
-   Native SegWit、P2WSH 与 PSBT
-   Passphrase 与隐藏钱包
-   UTXO、Coin Control 与地址管理

### 冷存储与多重签名

-   Sparrow Wallet 与 Watch-only Wallet
-   离线签名与二维码交易流程
-   2-of-3 Multisig
-   硬件签名器配置与恢复
-   助记词备份、长期保存与继承
-   不同设备、不同厂商与单点故障管理

## 安全研究与验证

安全不是购买一个设备，而是理解整个系统的安全边界。

### 硬件钱包安全

-   开源代码与固件验证
-   SHA256、GPG 签名与软件完整性
-   供应链与设备真实性检查
-   Secure Element 与开源硬件的取舍
-   USB、二维码与 SD 卡离线签名
-   硬件钱包攻击面与签名验证

### 熵源与密码学

-   随机数生成与健康检查
-   Dice-based Seed Generation
-   BIP39 熵与助记词校验
-   硬件随机数源的测试与验证

### 新兴安全议题

-   Dark Skippy 等硬件钱包攻击研究
-   AI 时代的硬件签名器安全边界
-   量子计算与比特币长期安全
-   Post-Quantum Bitcoin 进展

## 原创方法论与实践框架

### 狡兔三窟｜Three Burrows Strategy

**作者：九神二号**

**一套助记词，三个钱包，三种策略：预警、止损、守护。**

  钱包角色   主要用途                 策略
  ---------- ------------------------ ------
  哨兵钱包   观察异常资金活动         预警
  诱饵钱包   在胁迫场景中限制损失     止损
  主力钱包   保存长期持有的主要资金   守护

通过不同钱包角色与 Passphrase
的组合，探索分层管理和风险隔离。具体实施必须充分理解备份、恢复、资金分配和操作风险。

### Creation → In Use → At Rest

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

## 开源比特币生态

持续关注、研究和向中文用户介绍推动 Bitcoin Self-Sovereignty
的开源项目与工具。

-   [Sparrow Wallet](https://github.com/sparrowwallet/sparrow) ---
    比特币桌面钱包与多签协调工具
-   [SeedSigner](https://github.com/SeedSigner/seedsigner) --- DIY
    硬件签名器
-   [Krux](https://github.com/selfcustody/krux) --- 开源 DIY 签名器软件
-   [Specter DIY](https://github.com/cryptoadvance/specter-diy) --- DIY
    硬件与多签生态
-   [Faraday](https://faradayoffline.app/) --- USB
    启动的离线比特币钱包项目
-   [Custos OS](https://github.com/xmrstreetstore/custos-os) ---
    面向隐私与自主控制的操作系统项目
-   [BlueWallet](https://github.com/BlueWallet/BlueWallet) ---
    比特币移动钱包

我希望帮助更多中文用户接触这些项目，理解设计原理，并有能力亲自验证和实践。

## 视频教程与社区

我通过 YouTube 和 X 分享比特币自托管知识、DIY
硬件钱包教程、开源项目实践与安全研究。

**YouTube：** [九神二号](https://youtube.com/@ahr9992)

内容方向：

-   DIY Bitcoin Hardware Wallet 教程
-   Sparrow Wallet 与 Multisig
-   冷存储、离线签名与钱包恢复
-   硬件钱包安全与产品实践
-   开源 Bitcoin 项目介绍
-   AI 时代与后量子安全议题

**社区愿景**

建设一个中文 Bitcoin DIY
社区，让更多人能够自己制作硬件签名器、参与开源项目、交流安全实践，并从钱包使用者成长为真正理解自我托管的人。

## 合作与交流

欢迎 Bitcoin Only、Open Source Hardware、DIY Wallet、Self-Custody 和
Bitcoin Security 相关项目与社区交流合作。

-   开源比特币项目
-   DIY 硬件钱包开发者
-   比特币安全研究者
-   硬件钱包团队
-   比特币教育与社区组织

**Let's build a more sovereign Bitcoin ecosystem.**

------------------------------------------------------------------------

> 不要因为别人说一个设备安全，就盲目相信它。
>
> 理解它如何工作，验证你能够验证的部分，并对自己的密钥负责。

**Not your keys, not your coins.**

**九神二号｜AHR9992**\
Bitcoin Only · Self-Custody · DIY · Open Source
