# Digital Signature 白话趣说版 六位签名师与 Quantum 挑战

白话趣说版。面向只听过算法名字的听众；中文讲解，专业名词保留英文。

Alice 要批准“转账 100 元”，Eve 想把金额改成 10000 元。六种算法都要回答同一个问题：大家可以公开验凭证，为什么 Eve 却难以造一张新的？

**现场演示**　打开互动讲义可修改转账金额，查看原签名的验签结果。三组后量子动画可以暂停，也可以手动换输入。

[现场互动讲义：只改一个金额，签名还算数吗？](../docs/transfer.html)

![Falcon 动画：短箭头如何通过或失败](../docs/assets/falcon.gif)

下方是分步讲义和各算法的文字说明。

[RSA 到 PQC 白话趣说版 HTML](../docs/pqc-plain.html)

## 先看共同任务与四种安全基础

先认清两类老规则：RSA 的关键难题与“大数分解”有关；ECDSA、Ed25519 才用 Elliptic Curve。RSA 既有 Encryption 用法，也有 Signature 用法；这里选 RSASSA-PSS，与另外五位签名师做同一件事。

把 Private key 想成 Alice 的“秘密制证本领”，把 Public key 想成大家都能拿到的“验收规则”。Alice 用 Message 和秘密本领算出 Signature；别人把这三样东西一起检查：**Message、Signature、Public key**。

凭证跟这次 Message 绑定。把“100 元”改成“10000 元”，旧凭证就对不上；复制一份旧凭证，也不能让它变成另一张转账单的授权。

这不是把文件锁进箱子：内容可以人人看，Signature 负责帮助查来源和改动。还要先认准 Public key 确实属于 Alice；算法不会替你辨认现实中的“真老板”。

![common 分步动画 白话趣说版](../docs/assets/plain-common.gif)

四类基础可以先这样认识：**Integer Factorization** 是从大乘积找出因子；**Elliptic Curve** 是一套特殊的点运算规则；**Lattice** 像一张有大量坐标的规则点阵；**Hash** 像一台按固定规则生成摘要的机器。它们提供不同的“容易算、难伪造”的结构。

接下来不会让你计算曲线或高维坐标。只看签名师做了什么、验收员检查什么。图中的点阵是低维示意，Hash 的摘要也不是绝对不会重复的“唯一指纹”。

![四种安全基础 白话趣说版](../docs/assets/plain-foundations.png)

## 为什么 RSA 与 Curve Signature 受到 Quantum 威胁

![quantum 分步动画 白话趣说版](../docs/assets/plain-quantum.gif)

<strong>RSA 与 Curve Signature 是两种不同的老规则。</strong>RSA 公开一个大乘积，秘密与它的因子有关；ECDSA、Ed25519 公开一个 Curve point，秘密是生成它的数字。按合适参数使用时，普通计算机难以从这些公开资料恢复秘密。

<strong>Shor’s Algorithm 擅长抓住它们的某些隐藏数学规律。</strong>对 RSA，它从周期线索帮助找出因子；对 Curve Signature，它从 Group 里的关系找回秘密数字。可以把这种能力想成“有了针对规则的解题捷径”，不只是更快地挨个猜密码，也不是同时看见所有答案。

前提是未来有足够强的容错 Quantum Computer。Eve 一旦恢复签名所需的秘密，就能冒充 Alice 制造新的凭证；这不代表今天的设备已经做得到。

<strong>ML-DSA、FN-DSA 换了一类难题，SLH-DSA 换了一套 Hash 凭证结构。</strong>它们不是把老题目单纯做大，而是让那条已知捷径无法直接照搬。具体参数经过分析，使已知攻击仍然很昂贵。

所以“Post-Quantum”应理解成“按已知 Quantum 攻击来设计与选参数”，不是“需要 Quantum Computer 才能运行”，也不是“永远不可能伪造”。秘密被偷走，换哪位签名师都无济于事。

[Shor · Factoring and Discrete Logarithms](https://arxiv.org/abs/quant-ph/9508027) · [RFC 9958 · PQC for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html) · [NIST · PQC 项目状态](https://csrc.nist.gov/projects/post-quantum-cryptography)

## RSA / RSASSA-PSS 的运算流程

**Integer Factorization · Shor 风险**

先把内容按规范装配，再用秘密本领制作凭证

![rsa 分步动画 白话趣说版](../docs/assets/plain-rsa.gif)

1. **KeyGen · 乘起来容易**：Alice 挑两个很大的秘密素数，算出公开乘积，再配好签署和验收的参数。知道乘积，仍然很难找回两个因子。

2. **Sign · 做规范凭证**：先给转账单算摘要，配上 Salt 和 PSS 规定的格式，再用秘密签署参数计算，得到 Signature。不能省掉格式处理，直接对原文“算一下”。

3. **Verify · 恢复后验格式**：验收员用公开参数从凭证算回待检查的数据，再自己计算转账单摘要，核对 PSS 格式和内容是否一致。

**为什么难以伪造**：大家知道验收规则，但缺少秘密签署参数。Eve 如果能把那个大乘积拆回秘密因子，就可能重建签署本领；这也是 Quantum 攻击 RSA 的重要入口。

**讲述提示**：RSA 在本场用的是 Signature 身份。PSS 像严格的凭证格式，不是一把能挡住 Shor 的新锁。

[RFC 8017 · RSA / RSASSA-PSS](https://www.rfc-editor.org/rfc/rfc8017.html) · [NIST FIPS 186-5 · ECDSA / EdDSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## ECDSA 的运算流程

**Elliptic Curve · Shor 风险**

秘密算一张凭证，公开规则负责对账

![ecdsa 分步动画 白话趣说版](../docs/assets/plain-ecdsa.gif)

1. **KeyGen · 准备本领**：Alice 藏好一个秘密数字 d，按大家知道的点运算规则，算出公开点 Q。大家知道 Q，也不容易倒推出 d。

2. **Sign · 开这次凭证**：先给转账单算摘要，再生成这次专用的秘密数字 k。把摘要、k 和自己的 d 按规则组合，得到两个数字 (r, s)，这就是凭证。

3. **Verify · 公开对账**：验收员用转账单、(r, s) 和 Q 做一次公开计算。结果对得上就通过；改了金额，旧凭证通常就对不上。

**为什么难以伪造**：Eve 知道所有规则，也看得到凭证，但缺少秘密 d，难以替新转账单做出合格凭证。k 像敏感的一次性草稿：不同内容乱用同一份，可能把 d 泄露出去。

**讲述提示**：一句话：能公开检查，不代表能公开制作。这里的“凭证”是一串数据，不是可照着描的手写签名。

[NIST FIPS 186-5 · ECDSA / EdDSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## Ed25519 的运算流程

**Elliptic Curve · Shor 风险**

先留一个承诺，再交一份能对上的回答

![ed25519 分步动画 白话趣说版](../docs/assets/plain-ed25519.gif)

1. **KeyGen · 藏好种子**：从秘密 Seed 准备两样秘密材料：一个数字 a 和一段 Prefix；再算出大家能用来验收的 Public key A。

2. **Sign · 承诺加回答**：把秘密 Prefix 和这张转账单混合，按规则得到 r，先算出承诺 R。再由 R、A 和转账单算出题目 k；用秘密 a 做出回答 S。凭证就是 (R, S)。

3. **Verify · 两边对一遍**：验收员自己重算题目 k，再用公开规则检查“回答的一边”和“承诺加公开资料的一边”是否符合关系。转账单变了，题目也会跟着变。

**为什么难以伪造**：这里的题目由 Hash 自动产生，不用验收员在线出题。r 也不是固定密码，而是跟秘密材料及 Message 绑定。Eve 看得见题目，却缺少做合格回答所需的秘密。

**讲述提示**：同一 Key、同一 Message 的标准 Ed25519 会产生相同 Signature。这不等于可以把 Nonce 随意重用于不同 Message。

[RFC 8032 · Ed25519](https://www.rfc-editor.org/rfc/rfc8032.html) · [NIST FIPS 186-5 · ECDSA / EdDSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## ML-DSA 的运算流程

**Module Lattice · Post-Quantum 设计**

蒙住秘密做回答，不合格的草稿重写

![mldsa 分步动画 白话趣说版](../docs/assets/plain-mldsa.gif)

1. **KeyGen · 留公开线索**：Alice 准备一组秘密小数字，再通过很多条带小误差的计算，做出公开线索。知道线索，仍然很难还原秘密。

2. **Sign · 戴着面罩回答**：先用临时 Mask 遮住秘密的痕迹，给这张转账单生成一道 Challenge，再算 Response。草稿必须过筛：不符合范围等规则，就换一份 Mask 重新写。

3. **Verify · 照规则验收**：验收员用公开线索、Response 和少量 Hint 重建核对信息，重算 Challenge。既要“题目对”，也要“回答够小、格式合格”。

**为什么难以伪造**：想象一个多维的规则点阵：碰到某个答案并不难，难的是同时符合所有公开条件与大小限制。Alice 有秘密能高效出合格答案；Eve 没有。Mask 和筛选帮助防止多次凭证把秘密露出来。

**讲述提示**：“重写草稿”是正常设计，不是系统报错。安全也不是单靠“维度很多”四个字。

[NIST FIPS 204 · ML-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) · [CRYSTALS-Dilithium · Design](https://pq-crystals.org/dilithium/index.shtml)

## FN-DSA / Falcon 的运算流程

**NTRU Lattice · Post-Quantum 设计**

秘密导航找合格短路，公开地图检查结果

![fndsa 分步动画 白话趣说版](../docs/assets/plain-fndsa.gif)

1. **KeyGen · 地图与导航**：大家拿到同一张规则地图，Alice 另有秘密导航工具。地图对应 Public key，导航工具对应 Secret basis。

2. **Sign · 找到合格短路**：把转账单和 Salt 变成地图上的目标。Alice 借助秘密工具，按规定方式抽取一个附近的合格点；两者之间的短差值形成凭证的数学核心。

3. **Verify · 对点再量长度**：验收员根据公开地图和收到的信息补全这条短路，检查它对应正确目标，而且足够短。不需要拿到 Alice 的秘密导航。

**为什么难以伪造**：“到得了”和“走得短”必须一起满足。Eve 可以很容易做一条很长的路线，或者一条不对应目标的短路线；要同时通过两项检查才难。

**讲述提示**：“地图与短路”只帮你记住关系与长度。实际是高维向量运算与 Sampling，不是游戏迷宫，也不是找唯一最近点。FN-DSA 尚在标准化，图按 Falcon 机制绘制。

[Falcon Specification v1.2](https://falcon-sign.info/falcon.pdf) · [NIST · PQC 项目状态](https://csrc.nist.gov/projects/post-quantum-cryptography)

## SLH-DSA 的运算流程

**Hash-based · Post-Quantum 设计**

拿出局部凭证，沿树核对到同一个总章

![slhdsa 分步动画 白话趣说版](../docs/assets/plain-slhdsa.gif)

1. **KeyGen · 做好凭证树**：Alice 藏好能生成秘密材料的 Seed，公开树顶的 Root 和必要公开资料。Root 像“总验收编号”，不是一份可以直接盖到文件上的章。

2. **Sign · 按内容取凭证**：转账单与随机化信息决定要出示哪些凭证。FORS 先负责绑定内容，再附上由 WOTS+ 和多层 Tree 组成的认证材料，把它连接到顶层 Root。

3. **Verify · 一层层对上去**：验收员拿着转账单和凭证，沿 Hash chains 与树上的 Authentication paths 向上算。如果最后得到的 Root 与已信任的 Public key 一致，就通过。

**为什么难以伪造**：Hash 容易往前算，却难按要求倒推秘密或拼出能骗过检查的新凭证。换了金额，就需要另一套匹配材料；原来的凭证不能随便改装。

**讲述提示**：可以把它想成“局部证明，一路查到总档案”。真实 Signature 不是藏在树上的原文；Stateless 也不等于没有 Private key 或随便重用一次性秘密。

[NIST FIPS 205 · SLH-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf) · [SPHINCS+ · 官方介绍与资料](https://sphincs.org/)

## 六种算法放在一起看

| Algorithm | Sign 的核心动作 | Verify 的核心检查 | Quantum |
| --- | --- | --- | --- |
| RSA / PSS | Hash + PSS encoding + RSA 运算 | 恢复编码并检查 PSS 一致性 | 受 Shor 威胁 |
| ECDSA | Hash + secret Nonce + Curve arithmetic | 重构 Curve point，核对 r | 受 Shor 威胁 |
| Ed25519 | 派生 Nonce，构造 Commitment / Response | 核对 Group equation | 受 Shor 威胁 |
| ML-DSA | Mask、Challenge、Response，筛选重试 | 重算 Challenge + 边界检查 | Post-Quantum 设计 |
| FN-DSA / Falcon | Hash-to-point + Trapdoor Sampling | 公开关系 + Shortness | Post-Quantum 设计 |
| SLH-DSA | FORS + Hypertree 认证材料 | 沿 Hash paths 重构 Root | Post-Quantum 设计 |

**共同点<strong>：有 Private key 的一方生成 Signature，任何拥有可信 Public key 的人都能 Verify。</strong>差异**：RSA-PSS 恢复并核对编码；ECDSA 核对点坐标；Ed25519 核对 Group relation；ML-DSA 核对 Challenge 与范围；FN-DSA 核对公开关系与短向量；SLH-DSA 重构并核对 Root。

ML-DSA 已有 FIPS 204，SLH-DSA 已有 FIPS 205；FN-DSA / Falcon 仍在 NIST 标准化中。状态核对日期：2026-12-08。[NIST · PQC 项目状态](https://csrc.nist.gov/projects/post-quantum-cryptography)

## 讲解方案与资料

适合这类听众的讲解方法是：<strong>先演示一次 Sign / Verify，再逐种揭开“凭证怎么生成、规则怎么检查”。</strong>白话类比紧贴运算动作，不把所有算法混成同一把锁。专业版保留相同顺序，增加术语和可展开等式。

可以借鉴的官方材料分别提供不同层次的解释：RFC 8032 把 Ed25519 明确拆成 Key Generation、Sign、Verify；FIPS 204 §3.3 从 Commitment、Challenge、Response 解释 ML-DSA；Falcon 规范与 SPHINCS+ 资料分别给出短向量签名和 Hash-tree 签名的结构。它们主要仍面向技术读者，本稿把流程转绘成面向非技术听众的图解。

建议白话版用于现场主讲，专业版作为准备与答疑材料。每种算法只要求听众记住一个动作差异；公式不作为听众的学习目标。可安排 20–25 分钟覆盖全稿，此为内容安排建议，未经实测演讲计时。动画支持播放、暂停与逐步查看，默认暂停，便于跟随讲述。

[RFC 8032 · Ed25519](https://www.rfc-editor.org/rfc/rfc8032.html) · [NIST FIPS 204 · ML-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) · [Falcon Specification v1.2](https://falcon-sign.info/falcon.pdf) · [SPHINCS+ · 官方介绍与资料](https://sphincs.org/)

可借鉴的图解：[FIPS 205 Figure 1：完整签名结构](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf#page=18)；[Figure 12：Authentication path](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf#page=34)。本稿图形为原创简化重绘。
