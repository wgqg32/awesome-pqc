# Digital Signature 专业版 RSA 到 PQC 的运算流程

专业版。面向只听过算法名字的听众；中文讲解，专业名词保留英文。

从 KeyGen、Sign、Verify 看懂每种算法怎样工作，以及攻击者为什么难以伪造。主文只讲直觉与流程；核心等式放在展开区。

[RSA 到 PQC 专业版 HTML](../docs/pqc-professional.html)

## 先看共同任务与四种安全基础

RSA 基于 Integer Factorization 相关的安全基础；ECDSA 和 Ed25519 属于 Elliptic Curve Signature。本稿统一比较六种签名流程，其中 RSA 采用 RSASSA-PSS。RSA 也有 RSAES-OAEP 等 Encryption 方案，属于另一种用途。

Digital Signature 的输入是 Message 和 Private key，输出是一份 Signature。验证者拿到 Message、Signature 与可信的 Public key，运行 Verify，得到 Accept 或 Reject。**这里没有 Decrypt；Message 可以是公开的。**

例如 Alice 签署“转账 100 元”。攻击者把它改成“转账 10000 元”后，原 Signature 不应再通过 Verification。安全目标还包括：即使攻击者见过很多合法 Signature，也难以为未经授权的新 Message 制造可接受的 Signature。

Public key 必须可靠地绑定到 Alice。Verify 成功说明凭证符合该 Key 的验证规则，不自动证明现实身份、签署时间或真实意愿。

![common 分步动画 专业版](../docs/assets/professional-common.gif)

**Integer Factorization<strong> 关注从大整数恢复其素因子；对于 RSA，分解 Public modulus 可进一步求出 Private exponent。</strong>Elliptic Curve<strong> 提供带 Group operation 的点集；ECDSA 和 Ed25519 利用 Scalar multiplication 构造 Signature。</strong>Lattice<strong> 是由 Basis 的整数倍组合形成的离散点集；ML-DSA 和 FN-DSA 使用不同的高维 Lattice 构造。</strong>Hash** 把输入映射为 Digest；SLH-DSA 用 Hash chains 与 Trees 组织可验证的凭证。

这些 Signature 都会使用 Hash。只有“用到了 Hash”不足以叫 Hash-based Signature；Ed25519 的核心安全仍依赖 Elliptic Curve Discrete Logarithm Problem。

![四种安全基础 专业版](../docs/assets/professional-foundations.png)

## 为什么 RSA 与 Curve Signature 受到 Quantum 威胁

![quantum 分步动画 专业版](../docs/assets/professional-quantum.gif)

这里的“更容易”指相较最佳已知 Classical attack，足够强的容错 Quantum Computer 能利用结构性的算法优势；不是说今天的 Quantum 硬件已经能攻破这些实际部署。

<strong>RSA：</strong>将大整数分解转化为 Order finding，Shor’s Algorithm 利用 Quantum Fourier sampling 提取周期信息，再以 Classical processing 得到因子。得到 p、q 后，可利用 Public exponent 求出签名所需 Private exponent。PSS 仍不能消除这条 Key recovery 路径。

<strong>ECDSA 与 Ed25519：</strong>Shor 的 Discrete logarithm 路线利用 Group 的隐藏关系求解 ECDLP，从 Public key 恢复相应 Secret scalar，进而伪造 Signature。换用 Ed25519、加长现有 ECC Key，或给 ECC Signature 再套一次 Hash，都不把它变成 Post-Quantum Signature。

<strong>ML-DSA 与 FN-DSA：</strong>采用不同的 Lattice 难题及签名构造，Shor 对 ECDLP 的方法不能直接套用。安全来自对具体问题、参数和已知攻击的分析，而不是“维度高所以永远安全”。

<strong>SLH-DSA：</strong>依靠 Hash-based 构造，使用考虑已知 Quantum search 等攻击的参数；不能只用“Hash 不可逆”一句话推导抗量子安全。

PQC 可以运行在普通计算机上，目标是抵抗已知 Classical 与 Quantum attack。它不承诺永远没有新攻击；Private key 失窃、错误实现和未经认证的 Public key 仍会破坏系统安全。对本次签名主题，Quantum 风险是“冒充与伪造”，不是把 Signature 解密出 Message。

[Shor · Factoring and Discrete Logarithms](https://arxiv.org/abs/quant-ph/9508027) · [RFC 9958 · PQC for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html) · [NIST · PQC 项目状态](https://csrc.nist.gov/projects/post-quantum-cryptography)

## RSA / RSASSA-PSS 的运算流程

**Integer Factorization · Shor 风险**

Hash 与 PSS encoding 后签署，恢复编码后核验

![rsa 分步动画 专业版](../docs/assets/professional-rsa.gif)

1. **KeyGen**：生成合适的大素数 p、q，计算 N = p·q，选取 Public exponent e 并计算对应的 Private exponent d。Public key 为 (N,e)，Private material 含 d 及相关秘密参数。

2. **Sign**：Hash Message，并结合 Salt、Mask generation 与规范格式执行 PSS encoding，得到 Encoded message。用 Private exponent 执行 RSA signature primitive，输出 Signature。

3. **Verify**：用 Public key 对 Signature 执行 RSA verification primitive，恢复 Encoded message 候选；重新 Hash Message，检查 PSS 格式与一致性。Verifier 使用从编码中恢复的 Salt，不重新随机抽一个 Salt。

**为什么难以伪造**：在大数分解等已知攻击不可行的参数与正确实施条件下，攻击者难以为新 Message 生成有效 PSS Signature。Padding、Hash 与完整检查不可省略；裸 RSA 的幂运算本身不是安全的签名方案。

**讲述提示**：这里恢复的是 Encoded message 候选，之后仍要做 PSS Verification；不是用 Public key 解密原文。

[RFC 8017 · RSA / RSASSA-PSS](https://www.rfc-editor.org/rfc/rfc8017.html) · [NIST FIPS 186-5 · ECDSA / EdDSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## ECDSA 的运算流程

**Elliptic Curve · Shor 风险**

用一次性秘密构造可公开核对的 Curve relation

![ecdsa 分步动画 专业版](../docs/assets/professional-ecdsa.gif)

1. **KeyGen**：选取 Private scalar d；用固定 Base point G 算出 Public point Q = dG。Scalar multiplication 可高效计算，从 Q 反推 d 则是困难问题。

2. **Sign**：将 Message 的 Hash 按规范处理为 e；生成秘密 Nonce k，算出 R = kG，并从 R 的 x-coordinate 得到 r。再把 e、d、r、k 组合成 s，输出 Signature (r, s)。

3. **Verify**：检查格式和数值范围，用 Message、Public key Q 与 (r, s) 算出一个 Curve point；检查它的 x-coordinate 是否对应 r。验证者无需知道 d 或 k。

**为什么难以伪造**：核心依赖 ECDLP 与正确的 Signature 构造。秘密 Nonce k 泄露、偏置或跨不同 Message 重用，都可能暴露 Private key；ECDSA 也可以按规范采用 Deterministic nonce。

**讲述提示**：图中从 Secret 到 Public point 的箭头表示 Scalar multiplication，不是沿曲线按顺序走路。

[NIST FIPS 186-5 · ECDSA / EdDSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## Ed25519 的运算流程

**Elliptic Curve · Shor 风险**

Commitment 与 Response 满足同一个 Group equation

![ed25519 分步动画 专业版](../docs/assets/professional-ed25519.gif)

1. **KeyGen**：Hash 一份随机 Secret seed，得到经处理的 Secret scalar a 与 Secret prefix；Public key 为 A = aB，B 是固定 Base point。

2. **Sign**：从 Secret prefix 和 Message 确定性派生 Nonce r，算 Commitment R = rB；再 Hash R、A、Message 得到 Challenge k，算 Response S = (r + k·a) mod L，输出 (R, S)；L 是 Base point 的 Order。

3. **Verify**：重新计算 Challenge k；检查编码、范围以及 S·B 与 R + k·A 的 Group relation。RFC 8032 给出带 Cofactor 的检查形式，也允许更强的等式检查。

**为什么难以伪造**：Nonce 由秘密材料与 Message 派生，减少了对“每次签名现场生成随机数”的依赖；KeyGen 仍需可靠随机数，实施仍需防 Side-channel。核心依赖仍是 ECDLP。

**讲述提示**：Ed25519 与 ECDSA 不只是换一条 Curve；两者生成 Signature 和核对 Signature 的规则也不同。

[RFC 8032 · Ed25519](https://www.rfc-editor.org/rfc/rfc8032.html) · [NIST FIPS 186-5 · ECDSA / EdDSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf)

## ML-DSA 的运算流程

**Module Lattice · Post-Quantum 设计**

Mask → Challenge → Response → Rejection sampling

![mldsa 分步动画 专业版](../docs/assets/professional-mldsa.gif)

1. **KeyGen**：由 Seed 展开公开 Matrix A 和小系数 Secret vectors s₁、s₂；计算 t = A·s₁ + s₂。Public key 保存 A 的 Seed 与 t 的压缩高位；Private key 保留秘密材料和低位信息。

2. **Sign**：生成 Mask y，计算 Commitment 的高位 w₁；将其与绑定 Message、Public key 的摘要一起 Hash，形成 Challenge c。算 Response z = y + c·s₁，再做边界检查与 Rejection sampling：不合格就换 y 重试，合格才输出 Challenge digest、z 和 Hint。

3. **Verify**：用 Public key、z、Challenge 与 Hint 重构 Commitment 的高位；重算 Hash，检查 Challenge digest 是否一致，并检查 z 与 Hint 的限制。任何关键检查失败都 Reject。

**为什么难以伪造**：公开关系带有小误差，秘密隐藏在高维结构中；伪造还要同时满足 Message 绑定与短响应约束。FIPS 204 的安全基础包括 MLWE 与 SelfTargetMSIS。Rejection sampling 用于控制输出分布、避免泄露秘密并保证正确性，不能省略。

**讲述提示**：默认 Hedged signing 同时使用秘密派生材料与新随机数；规范也允许 Deterministic 变体。

[NIST FIPS 204 · ML-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) · [CRYSTALS-Dilithium · Design](https://pq-crystals.org/dilithium/index.shtml)

## FN-DSA / Falcon 的运算流程

**NTRU Lattice · Post-Quantum 设计**

Hash-to-point → Trapdoor sampling → Shortness check

![fndsa 分步动画 专业版](../docs/assets/professional-fndsa.gif)

1. **KeyGen**：构造 NTRU Lattice，公开描述其关系的 h；保留同一 Lattice 的 Secret short basis，作为能高效生成短解的 Trapdoor。

2. **Sign**：将 Message 与公开随机 Salt 映射成目标 c。使用 Secret basis 和 Discrete Gaussian Sampling，生成满足公开关系的短 pair (s₁, s₂)；按 Falcon 规范编码 Salt 与 s₂，超界或编码不合格时重试。

3. **Verify**：重新算出 c，解码 s₂，用 Public key 补出 s₁；检查 Encoding 与整个 pair 的 Norm 是否在限制内。只有“满足关系”且“足够短”才有效。

**为什么难以伪造**：仅满足方程并不难，但同时满足短向量约束很难。Secret basis 让合法方能高效按规定分布 Sampling；分布正确性也关系到是否泄露 Private key。

**讲述提示**：这里按 Falcon 公开规范说明核心机制。FN-DSA 仍在 NIST 标准化中；不能把 Falcon 的编码细节当作未来 Final FIPS 206。状态核对：2026-12-08。

[Falcon Specification v1.2](https://falcon-sign.info/falcon.pdf) · [NIST · PQC 项目状态](https://csrc.nist.gov/projects/post-quantum-cryptography)

## SLH-DSA 的运算流程

**Hash-based · Post-Quantum 设计**

FORS 绑定 Message，Hypertree 把凭证连接到 Public root

![slhdsa 分步动画 专业版](../docs/assets/professional-slhdsa.gif)

1. **KeyGen**：生成 Secret seeds 与 Public seed，按 Hash-based 结构计算顶层 Tree root。Public key 包含 Public seed 与 Root；Private key 保留生成秘密值所需的 Seed 等材料。

2. **Sign**：由随机化值 R、Public key 和 Message 得到 Digest 与位置索引。FORS 签署 Digest；随后用由 WOTS+ 和 XMSS Trees 组成的 Hypertree 认证 FORS public key，生成多层 Signature 与 Authentication paths。

3. **Verify**：从 Message 与 Signature 重算 Digest 和索引，恢复 FORS public key，再通过 WOTS+ 与各层 Authentication path 逐层重构 Root；最后与 Public key 的 Root 比较。

**为什么难以伪造**：攻击者若想为新 Message 构造通往同一可信 Root 的合格凭证，需要攻破相应 Hash 安全性质或整个构造。参数计入已知 Quantum attack；“Stateless”指无需持久维护每次签名的已用叶节点计数。

**讲述提示**：SLH-DSA 不是简单把 Hash(Message) 当 Signature。Hash chains、FORS、Authentication paths 与 Hypertree 共同完成可公开验证的签名。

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

## 运算关系参考

### RSA / RSASSA-PSS 核心运算关系

以下为双素数 RSA 的讲解关系，省略完整 KeyGen 约束与编码转换。

`N = p·q; λ(N) = lcm(p−1,q−1); e·d = 1 mod λ(N)`

`EM = EMSA-PSS-ENCODE(M, modBits−1); m = OS2IP(EM)`

`Signature representative s = mᵈ mod N`

Verify：`m′ = sᵉ mod N`，转换成候选 EM 后运行 `EMSA-PSS-VERIFY(M, EM, modBits−1)`；长度、范围和编码检查必须通过。这不是对原文直接作幂运算。

### ECDSA 核心运算关系

以下省略完整编码与异常处理。n 是 Base point G 的 Order，e 是按规范截取的 Hash 值。

`Q = dG`

`R = kG; r = x(R) mod n; s = k⁻¹(e + r·d) mod n`

Verify：`u₁ = e·s⁻¹ mod n; u₂ = r·s⁻¹ mod n; X = u₁G + u₂Q`

要求 `1 ≤ r,s < n`、X 不是 Point at infinity，且 `x(X) mod n = r`。Nonce 与所有 Private material 都必须保密。

### Ed25519 核心运算关系

这里讲 RFC 8032 的 Pure Ed25519。a 和 Prefix 由 SHA-512(Secret seed) 按规范处理得到；L 是 Base point 的素数 Order。

`A = aB; r = H(Prefix || M) mod L; R = rB`

`k = H(Encode(R) || Encode(A) || M) mod L; S = (r + k·a) mod L`

RFC 的验证关系为 `8·S·B = 8·R + 8·k·A`；同时检查点编码、`0 ≤ S < L` 等。规范允许以 `S·B = R + k·A` 的更强检查代替该关系。Ed25519ctx / Ed25519ph 的输入处理不同。

### ML-DSA 核心运算关系

核心关系在 Polynomial ring 中计算；以下展示结构，省略编码与参数细节。

`t = A·s₁ + s₂; t = 2ᵈ·t₁ + t₀; pk = (ρ, t₁)`

`w = A·y; w₁ = HighBits(w); c̃ = H(μ || Encode(w₁)); c = SampleInBall(c̃)`

`z = y + c·s₁; Signature = (c̃, z, h)`

Verify 重构 `w₁′ = UseHint(h, A·z − c·t₁·2ᵈ)`，检查 `c̃ = H(μ || Encode(w₁′))` 及 Norm、Hint、Encoding 限制。μ 绑定 Public key、Message 与 Context；Rejection sampling 和 Hint 生成须遵循 FIPS 204。

### FN-DSA / Falcon 核心运算关系

以下为 Falcon v1.2 的关系，在 `R = Z[x]/(xⁿ + 1)` 中，q = 12289。

`fG − gF = q; h = g / f mod q`

`Secret basis B = [[g, −f], [G, −F]]`

`c = HashToPoint(Salt || M); s₁ + h·s₂ = c mod q`

Verify 用 `s₁ = centered_mod_q(c − h·s₂)` 重构另一半，再要求合法编码和 `||(s₁,s₂)||² ≤ floor(β²)`。仅有等式不够；不加长度限制，随便选 s₂ 也能算出一个 s₁。

### SLH-DSA 核心运算关系

简化结构；实际含 Domain separation、Address、参数化 Hash 与长度检查。

`pk = (PK.seed, PK.root)`

`(md, idx_tree, idx_leaf) = H_msg(R, PK.seed, PK.root, M′)`

`Signature = R || FORS signature || Hypertree signature`

`FORS signature + md → FORS public key`

`FORS public key → WOTS+ verification + XMSS paths → reconstructed root`

最终要求 `reconstructed root = PK.root`。每层 WOTS+ 认证下一层的 Root，最底层认证 FORS public key。

## 讲解方案与资料

适合这类听众的讲解方法是：<strong>先演示一次 Sign / Verify，再逐种揭开“凭证怎么生成、规则怎么检查”。</strong>白话类比紧贴运算动作，不把所有算法混成同一把锁。专业版保留相同顺序，增加术语和可展开等式。

可以借鉴的官方材料分别提供不同层次的解释：RFC 8032 把 Ed25519 明确拆成 Key Generation、Sign、Verify；FIPS 204 §3.3 从 Commitment、Challenge、Response 解释 ML-DSA；Falcon 规范与 SPHINCS+ 资料分别给出短向量签名和 Hash-tree 签名的结构。它们主要仍面向技术读者，本稿把流程转绘成面向非技术听众的图解。

建议白话版用于现场主讲，专业版作为准备与答疑材料。每种算法只要求听众记住一个动作差异；公式不作为听众的学习目标。可安排 20–25 分钟覆盖全稿，此为内容安排建议，未经实测演讲计时。动画支持播放、暂停与逐步查看，默认暂停，便于跟随讲述。

[RFC 8032 · Ed25519](https://www.rfc-editor.org/rfc/rfc8032.html) · [NIST FIPS 204 · ML-DSA](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.204.pdf) · [Falcon Specification v1.2](https://falcon-sign.info/falcon.pdf) · [SPHINCS+ · 官方介绍与资料](https://sphincs.org/)

可借鉴的图解：[FIPS 205 Figure 1：完整签名结构](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf#page=18)；[Figure 12：Authentication path](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf#page=34)。本稿图形为原创简化重绘。
