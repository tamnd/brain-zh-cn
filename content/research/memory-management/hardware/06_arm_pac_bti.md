---
title: "Arm PAC + BTI"
description: "Arm PAC + BTI"
tags: ["memory-safety", "hardware"]
weight: 60
date: 2026-05-18T17:00:00+07:00
---

> 指针验证码在未使用的高位中对代码/数据指针进行签名； 分支目标识别将间接跳跃限制在合法着陆点。 两者都搭载在每一个现代 Arm 上。 

## §1 出处

 - Arm，“为复杂软件提供保护：指针身份验证、BTI 和 MTE”。 学习架构 PDF。 https://developer.arm.com/-/media/Arm%20Developer%20Community/PDF/Learn%20the%20Architecture/Providing%20protection%20for%20complex%20software.pdf
 - Arm 新闻编辑室，“只需轻轻一按编译器开关即可提高安全性：PAC + BTI。” https://newsroom.arm.com/blog/pac-bti
 - Liljestrand 等人，“PACStack：经过身份验证的调用堆栈。” USENIX 安全 2021。 https://www.usenix.org/conference/usenixsecurity21/presentation/liljestrand
 - Google 零号项目，“JITSploitation III：颠覆控制流程”。 2020 年（针对 iOS 上的 JSC 的 PAC 绕过）。 https://googleprojectzero.blogspot.com/2020/09/jitsploitation- Three.html
 - Exodus Intelligence，“哎呀 Safari，我想你洒了东西！” 2025 年 8 月（WebKit DFG 中的 CVE-2024-44308 的 PAC + APRR 绕过）。 https://blog.exodusintel.com/2025/08/04/oops-safari-i-think-you-spilled-something/
 - WebKit 提交“让在 JIT 代码中获得 PAC 签名小工具变得更加困难。” 2024 年 5 月。https://github.com/WebKit/WebKit/commit/3e3d0883c84955472ece1b2f2e63f31522c5440d
 - Arm 社区博客，“在 Linux 的 AArch64 上启用 PAC 和 BTI”。 https://developer.arm.com/community/arm-community-blogs/b/architectures-and-processors-blog/posts/enabling-pac-and-bti-on-aarch64
 - Apple 开发人员，“准备您的应用程序以使用指针身份验证。” https://developer.apple.com/documentation/security/preparing-your-app-to-work-with-pointer-authentication

 ## §2 机制

 **PAC**（Armv8.3-A，v8.5+ 和 v9 中强制）。 CPU 最多有 5 个 128 位密钥（`IA`,`IB`,`DA`,`DB`,`GA`）。 每个 PAC 指令（`PACIASP`,`PACIA`,`PACDA`等）通过（指针、64 位上下文、密钥）计算加密 MAC（通常是 v9 内核上的 QARMA-64 或 QARMA3），并将结果放置在指针的未使用的高位中（位 63:VA，具体取决于 TCR 配置）。 配套的`AUT*`指令重新计算 MAC，并在成功时将 PAC 字段清零，或在失败时将指针翻转到非规范值； 随后出现取消引用错误。 

典型用法：
 - 函数序言：`PACIASP`根据 SP-as-context 对链接寄存器进行签名，并将其存储在堆栈中。 
- 函数尾声：`AUTIASP; RET`验证并返回。 覆盖返回槽的堆栈粉碎现在会触发转换错误`RET`。 
- Vtables、函数指针、语言级成员指针：符号 with`PACDA`/`PACIA`针对包含对象的地址。 

**BTI** (Armv8.5-A)。 每个合法间接分支目标的第一条指令必须是`BTI`*着陆垫*指令。 四种口味：`BTI c`（称呼），`BTI j`（跳），`BTI jc`（任一），以及由提供的隐式着陆垫`PACIASP`/`PACIBSP`。 到非 BTI 目标的间接分支会引发分支目标异常 (`#BTI`）。 BTI 消除了绝大多数有用的 JOP/COP 小工具，而无需触及指针编码。 

**Armv8.1-M**（Cortex-M85、M52）上的 PACBTI 为微控制器带来了相同的保护，但密钥模型更简单。 

## §3 威胁模型 + 保证

 - **后沿 CFI**：返回地址上的 PAC 会阻止 ROP 链接，除非攻击者可以 (a) 泄漏签名指针并在匹配上下文中重用它，或者 (b) 泄漏 PAC 密钥（保存在 EL1/EL2/EL3 系统寄存器中，通常无法从 EL0 访问）。 
- **前沿 CFI**：vtable/fnptr 条目上的 PAC + BTI 着陆垫极大地减少了间接跳转小工具。 NSA 报告称，Linux 发行版中的可用设备减少了 50 倍； Arm 报告 glibc 中的小工具减少了 97% 以上。 
- **不受保护**：PAC具有64-VA宽度的有效位； 在 48 位 VA 上，它是大约 15 位的 MAC — 如果进程能够承受这么多故障，则可以在大约 32 K 的尝试中进行暴力破解。 很多设计都添加了`SIGSEGV → kill`使这变得不切实际。 
- **侧通道**：PAC 验证一直是时序泄漏研究的主题； 目前的共识是，泄漏率太低，无法在典型的工艺寿命中对 MAC 进行去随机化。 
- **JIT 特定**：JIT 必须对其新发出的代码指针进行签名（将新生成的函数作为签名的可调用函数交还给解释器）。 如果攻击者可以访问签名小工具，则可以为“某些”上下文伪造 PAC； 这就是 JSC 在 2018 年 → 2024 年 → 2025 年期间一直强化的目标。 

## §4 生产状况（2026 年 5 月）

 - **Apple Silicon**：A12（2018 年 9 月）在生产中引入了 ARM64e。 此后的每部 iPhone、iPad 和 Mac 都使用 PAC 来获取内核返回地址、vtable 指针、Objective-C`isa`指针、有符号函数指针 (`__ptrauth(...)`限定符）、JavaScriptCore JIT 发出的代码指针等等。 内核和 Safari 编译时使用`-arch arm64e`和明确的`__ptrauth`注释。 从 M4 (2024) 和 M5 (2025) 开始，Apple 使用 QARMA3 来提高性能。 
- **Android**：AArch64 Linux 内核从 5.7 开始就为内核提供了 PAC，从 5.10 开始为内核提供了 BTI，并通过`-mbranch-protection=standard`自 Android 12 起。配备 Tensor G3/G4 的 Pixel 8/9 广泛使用 PAC+BTI。 
- **Linux glibc**：glibc 2.36 (2022) 中的 PACBTI 基线支持； 在 AArch64 软件包的默认 Ubuntu 24.04 和 RHEL 10 (2025) 版本中完全启用。 
- **Microsoft Windows-on-Arm**：自 Win 11 23H2 起默认为返回地址提供 PAC。 
- **NSA / DoD 证明**：美国空军和选定的 DoD 系统要求自 2024 年起在 Arm 上使用 PAC+BTI。 
- **JavaScriptCore JIT 签名**：自 2018 年起在 Apple Silicon 上部署。 实际的 JIT 端 PAC 代码位于 Apple 内部`WebKitSupport`，而不是开源 WebKit 存储库。 2024 年 5 月的承诺“让在 JIT 代码中获得 PAC 签名小工具变得更加困难”反映了 2024-2025 年持续的强化。 CVE-2024-44308（2024 年 11 月）显示 DFG 未初始化变量错误仍然可以与 PAC+APRR 旁路基元链接以逃避渲染器 - Apple 修补了底层错误而不是 PAC 旁路类。 

## §5 软件模拟成本

 PAC 等效软件签名：

 - **用于返回地址保护的软件影子堆栈**（无 MAC）：根据调用密度，速度减慢约 5-10%； LLVM 有`-fsanitize=safe-stack`和`-fsanitize=shadow-call-stack`。 
- **软件中的加密 MAC 指针签名**：极其昂贵（如果使用 HMAC，则速度减慢约 50%；如果使用截断的 SipHash，速度减慢约 10-20%）。 没有广泛部署。 
- **CFG (Microsoft Control Flow Guard)**：有效间接调用目标的位图，约 1-2% 的开销。 用于代替 Windows x86 和 ARM64 上的 BTI（即使 BTI 可用，Windows 也使用 CFG）。 

总的来说：PAC+BTI **硬件**大约是免费的（大多数工作负载的开销百分比为个位数）。 使用影子堆栈 + CFG，相同工作负载上的纯软件前向+后向 CFI 为 5-15%，如果采用加密签名，则效率更高。 

## §6 Mochi 适配说明

 vm3 的字节码解释器不存在前沿 CFI 问题：分派是表索引跳转到编译到 Mochi 运行时二进制文件中的解释器处理程序。 这些处理程序地址不是用户可控的。 **vm3-classic 在用户态意义上本质上不受 ROP/JOP 影响**，因为用户字节码无法合成本机代码。 

**vm3jit**（JIT 执行路径，MEP-39）的情况发生了变化。 一旦 Mochi 代码降低到原生 AArch64：

 - JIT 函数的返回值必须是可签名的； 否则，单元层中的内存损坏错误（已被 MEP-40 很大程度上关闭）逃逸后将落在损坏的返回槽上。 
- 如果强制执行 BTI，JIT 发出的间接调用（类型类分派、关闭调用）必须以 BTI 着陆点为目标。 
- JIT 本身必须在接口后面保存签名原语，而该接口不会成为通用的伪造工具——这正是 JSC 的教训。 

vm3 目前的不足之处：vm3jit (MEP-39) 通过 Go 发出 AArch64 代码`asm`包装不一致`-mbranch-protection`赋能； 特别是在 Apple Silicon Mac 上，生成的代码不会签署返回值。 MEP-41 的 **最小添加** 是：

 1. 发出一个`PACIASP`/`AUTIASP`每个 JIT 函数都与`_jit_call`当运行时检测到 PAC 支持时的 ABI。 
2. 发射`BTI c`在 JIT 代码中的每个间接调用着陆处。 
3. 将 Cell 生成的哈希值插入到 PAC 上下文中，这样过时的 Cell 就不能被重复使用来伪造签名的返回地址。 

参考：MEP-40（其生成提供 PAC 上下文的 Cell）、MEP-39（需要签名的 JIT）。 

“在 Cell 中生成”+“PAC over (return, gen)”的组合是一种软件-软件-硬件组合：软件 gen-check 可以阻止软件影子堆栈捕获的数据损坏路径，而硬件 PAC 可以阻止残留的返回地址损坏。 

## §7 MEP-41 设计的开放问题

 1. vm3jit 是否应该在 Apple Silicon / Tensor / Cortex 上运行时*要求* PAC，还是保持尽力而为？ 
2. 我们签名的上下文是什么——功能框架、当前效果域、接收器的生成？ 每种选择都有不同的安全性和可调试性影响。 
3、BTI在Cortex-A715+中是强制的； 我们是否有针对旧内核或非 Arm 目标的 AArch64 构建的备份 CFG 样式表？ 
4. JIT 签名密钥：谁拥有它们，以及它们如何在 vm3jit 重新编译中轮换？ 
5. vm3 是否有一个有意义的 PAC-on-data-pointers 故事 - 例如，用以下命令签署 *cell 指针到slab*`PACDA`使内存泄露不会产生可伪造的句柄？
