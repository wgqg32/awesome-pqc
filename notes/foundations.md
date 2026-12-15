# PQC 分享第一部分 Elliptic Curve Lattice 与 Hash

面向零基础听众的分享第一部分。通过三组图认识 Elliptic Curve、Lattice 和 Hash，再理解它们在 Post-Quantum Cryptography（PQC）中的不同位置。中文解释，专业名词保留英文。

[PQC 分享第一部分 HTML 文档](../docs/foundations.html) — 下载后可离线打开，图示保留矢量清晰度，并可打印或保存为 PDF。

## 先区分它们解决什么问题

<strong>Elliptic Curve、Lattice 和 Hash 不是三个可以直接替换的 Encryption Algorithm。</strong>前两者是数学结构与方案基础；Hash 是一种 Cryptographic Primitive。PQC 关注的是：面对足够强的 Quantum Computer，如何继续安全地建立 Key 和验证 Digital Signature。PQC 可以在普通计算机上运行。[IETF RFC 9958](https://www.rfc-editor.org/rfc/rfc9958.html)

| 名词 | 零基础理解 | 典型输出 |
| --- | --- | --- |
| Encryption | 用 Key 把内容隐藏，授权方可 Decrypt | Ciphertext |
| Key Agreement / KEM | 让通信双方得到 Shared Secret，供后续保护通信使用 | Shared Secret；KEM 还传递 Encapsulation ciphertext |
| Digital Signature | 用 Private key 签署，用 Public key 验证来源与内容是否被改动 | Signature |
| Hash | 给内容生成固定长度的 Digest | Digest；没有通用的 Decrypt 操作 |

## Elliptic Curve

### 看图认识离散点上的运算

Elliptic Curve 是满足某类方程的数学结构。常用 ECC 在 **Finite Field** 上运算，因此图中是离散的点。图里的 **mod 17** 表示结果按除以 17 的余数计算；这是便于展示的 Toy example，不具备实际安全性。完整点集还包含未画出的 **Point at Infinity**。[NIST 基础说明](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=934896)

[Elliptic Curve 的离散点与 Scalar Multiplication](../docs/assets/curve.html)

### 为什么能用于 Public-key Cryptography

公开 **Base point G**，秘密选择 **Private key k**，通过 **Scalar Multiplication** 得到 **Public key Q = kG**。这里的 Multiplication 指按点的专门加法规则重复运算，不是把两个坐标分别乘以 k，也不是沿曲线走 k 步。

在合适的曲线与参数下，由 k 和 G 算 Q 容易；只知道 G 和 Q，反求 k 很难，这就是 **Elliptic Curve Discrete Logarithm Problem（ECDLP）**。**ECDH** 用于 Key Agreement，**ECDSA** 用于 Digital Signature。足够强的 Quantum Computer 可用 **Shor’s Algorithm** 攻击 ECDLP，因此这些传统 ECC 方案不是 PQC。[IETF RFC 9958](https://www.rfc-editor.org/rfc/rfc9958.html)

## Lattice

### 从规则点阵到带 Noise 的方程

把两个不在同一直线上的 **Basis vectors b₁、b₂** 做整数倍组合，会得到一片规则点阵，这就是二维的 **Lattice**。图中的 v 是其中一个点；加入小量 **Noise e** 后，观测点变为 t。二维图只帮助理解 Basis 和 Noise，不能把肉眼找最近点当作 ML-KEM 的实际算法。

更接近实际的入口是 **Learning With Errors（LWE）**：公开 A 和 t，隐藏 s，并满足 **t = A·s + e (mod q)**。A 可理解为一张数字表，s 是隐藏的一组数字，e 是小量 Noise；mod q 让运算在有限范围内循环。若没有 Noise，问题会更像普通方程求解；适当加入 Noise 并采用足够维度和正确参数后，恢复 s 被认为很难。

[Lattice 的 Basis Noise 与 LWE](../docs/assets/lattice.html)

**ML-KEM** 使用 **Module-LWE** 建立 Shared Secret；**ML-DSA** 是另一种 Lattice-based Digital Signature。它们的用途与构造不同。当前没有已知可高效破解合适参数下这些标准方案的 Classical 或 Quantum 方法，但这不是“绝对不会被破解”的证明。[FIPS 203](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf) · [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

## Hash

### 把 Message 变成 Digest

**Cryptographic Hash Function** 把 Message 映射为 Digest。例如 **SHA-256** 输出固定 256 bits，也就是 64 个 Hexadecimal characters。下面使用真实计算结果：UTF-8 的 Hello 和 hello 只相差 1 个 input bit，但 Digest 有 **125/256 bits** 不同。这展示 **Avalanche Effect** 的直觉；单次示例不能证明整个算法安全。

[SHA-256 的 Avalanche Effect](../docs/assets/hash.html)

**Hash 不是 Encryption**：没有一个通用的 Key 可以把 Digest Decrypt 回 Message。“指纹”是便于理解的比喻，并不意味着绝对唯一。只提供一个可以被一起替换的 Digest，也不能证明 Message 来自谁。[NIST Hash Functions](https://csrc.nist.gov/projects/hash-functions)

| 属性 | 希望攻击者难以完成的事 |
| --- | --- |
| Preimage Resistance | 给定 Digest，找到任意一个对应的 Message |
| Second Preimage Resistance | 给定一个 Message，找到另一个具有相同 Digest 的 Message |
| Collision Resistance | 自由寻找两个不同、但 Digest 相同的 Message |

**Hash-based Signature** 把 Hash 与专门的签名结构组合；例如 **SLH-DSA** 是 Stateless Hash-Based Digital Signature。Hash 本身、一棵 Merkle Tree，或者“对 Message 做一次 Hash”，都不等于完整的 SLH-DSA。[FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

## 三者的区别与 PQC 位置

| 比较项 | Elliptic Curve | Lattice | Hash |
| --- | --- | --- | --- |
| 是什么 | 数学结构，ECC 方案的基础 | 数学结构，许多 PQC 方案的基础 | Cryptographic Primitive |
| 图中直觉 | 知道 k 容易得到 kG，反向恢复 k 很难 | 从带 Noise 的高维关系中恢复 Secret 很难 | 容易生成 Digest，难以找 Preimage 或 Collision |
| 常见用途或构造 | ECDH、ECDSA | ML-KEM、ML-DSA | SHA-256；Hash-based Signature 如 SLH-DSA |
| Quantum 影响 | Shor’s Algorithm 威胁 ECDLP | 合适参数下被认为能抵抗已知 Quantum 攻击 | Quantum 搜索影响安全裕量；不等同于 Shor 对 ECC 的攻击 |
| 本身能否直接加密文件 | 单靠曲线不行，需要具体方案与协议 | 单靠点阵不行；ML-KEM 建立 Shared Secret | 不行，Hash 没有通用的 Decrypt |

**Grover’s Algorithm** 对无结构搜索提供理想化平方根加速。以理想 n-bit Hash 的 Preimage 搜索为例，查询量从约 2ⁿ 变为约 2ⁿᐟ²；这不是实际攻击耗时，也不能直接套到 Collision 上。因此不要把 Hash 的所有安全属性概括成“统一减半”。[IETF RFC 9958](https://www.rfc-editor.org/rfc/rfc9958.html)

### 把基础与具体标准连起来

| 基础 | 标准或方案 | 负责什么 |
| --- | --- | --- |
| Elliptic Curve | ECDH / ECDSA | 传统 Key Agreement / Digital Signature |
| Lattice | ML-KEM · FIPS 203 | Key Encapsulation Mechanism，建立 Shared Secret |
| Lattice | ML-DSA · FIPS 204 | Digital Signature |
| Hash | SLH-DSA · FIPS 205 | Stateless Hash-Based Digital Signature |

分享时可用这句话收束：**Elliptic Curve 看点运算，Lattice 看带 Noise 的高维结构，Hash 看从 Message 到 Digest 的单向映射；PQC 选择能抵抗已知 Quantum 攻击的方案来完成不同任务。**

## References

以下为本部分引用的一手资料。标准范围与来源核对日期：2026-12-08。

- [NIST FIPS 203 · ML-KEM](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.203.pdf)

- [NIST FIPS 204 · ML-DSA](https://csrc.nist.gov/pubs/fips/204/final)

- [NIST FIPS 205 · SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final)

- [NIST · Hash Functions](https://csrc.nist.gov/projects/hash-functions)

- [IETF RFC 9958 · Post-Quantum Cryptography for Engineers](https://www.rfc-editor.org/rfc/rfc9958.html)

- [NIST · Cryptographic Standards in a Post-Quantum Era](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=934896)
