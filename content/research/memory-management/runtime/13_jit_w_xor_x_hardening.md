---
title: "现代 JIT 中的 W^X 执行"
description: "每个交付 JIT 在第一天必须执行的操作才能达到生产级：永远不要有一个代码页同时对同一线程可写和可执行。 Apple Silicon 上的 MAP_JIT + pthread_jit_write_protect_np，mprotect 在其他地方跳舞，硬件影子堆栈（Intel CET、ARM BTI）越来越强制。"
tags: ["memory-safety", "runtime"]
weight: 130
date: 2026-05-18T17:00:00+07:00
---

## §1 出处

 - **Apple Silicon 模型。** Apple 平台安全指南和：https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon。 Apple Silicon 通过 M 系列内存权限扩展强制执行每线程 W^X。 
- **强化的运行时权利。**`com.apple.security.cs.allow-jit`,`com.apple.security.cs.allow-unsigned-executable-memory`，较新的`jit-write-allowlist`。 https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.security.cs.allow-jit。 
- **JSC 于 2015 年首创** MAP_JIT + pthread_jit_write_protect_np 模式； Firefox、V8、.NET、asmjit 紧随其后。 
- **英特尔 CET。** https://www.intel.com/content/www/us/en/developer/articles/technical/software-security-guidance/technical-documentation/speculative-execution-side-channel-mitigations.html，内核文档 https://www.kernel.org/doc/html/next/x86/shstk.html。 自 W10 19H1 起在 Windows 上默认启用，自 6.4 (2023) 起在 Linux 上默认启用。 
- **ARM BTI**（分支目标识别）：Armv8.5-A 的一部分。 Apple Silicon 上的 JSC 将其用于 IBT 等效防护装置。 

## §2 机制

 威胁：JIT 代码页具有独特的危险性。 如果攻击者可以写入页面然后执行它，他们就可以轻松注入 shellcode。 **W^X（写入-异或-执行）**表示：任何给定页面都是*可写*或*可执行的，绝不能两者兼而有之。 JIT 两者都需要——发出代码，然后运行它。 

### 每线程权限（Apple Silicon）

 Apple Silicon 的 CPU 实现了每线程权限翻转：

 1.`mmap(..., MAP_JIT, ...)`分配一个从 R-X 开始的页面。 所有线程都看到 R-X。 
2.`pthread_jit_write_protect_np(false)`将调用线程的视图翻转为 RW-（其他线程仍然看到 R-X）。 
3. JIT 编写/修补代码。 
4.`pthread_jit_write_protect_np(true)`翻转回 R-X。 
5.`sys_icache_invalidate()`超过修补范围。 
6. 执行。 

关键规则：**切勿在一个线程具有写入权限的线程之间共享 MAP_JIT 区域**。 权限提升原语是“线程 A 写入，线程 B 执行”——这正是这种设计所阻止的每个线程的情况。 

### 页面权限舞蹈（Intel、ARM Linux、Windows）

 没有每线程权限翻转； 使用`mprotect`:

 1.`mmap(..., PROT_READ | PROT_EXEC, ...)`。 
2. 打补丁：`mprotect(page, len, PROT_READ | PROT_WRITE)`→ 写 →`mprotect(page, len, PROT_READ | PROT_EXEC)`→ 刷新 icache。 

比每线程翻转更昂贵，但普遍便携。 

### 硬件影子堆栈和 IBT（Intel CET、ARM BTI）

 一旦 W^X 就位，下一个攻击面就是 ROP/JOP：将合法的代码小工具链接在一起来执行攻击者选择的操作。 防御：

 - **影子堆栈 (CET)。** 硬件管理的第二堆栈记录返回地址。 不匹配`ret`→ 控制保护故障。 自 19H1 起在 Windows、Linux 6.4+ 上默认启用。 
- **间接分支跟踪 (CET-IBT)。** 间接调用/跳转必须落在`ENDBRANCH`操作说明; 否则故障。 JIT 代码必须发出`ENDBR64`在每个间接呼叫着陆场。 .NET 运行时问题 #47309 跟踪 .NET 工作。 
- **ARM BTI。** 与 CET-IBT 类似，但具有 ARM 风格：`BTI c`/`BTI j`指令，由硬件强制执行。 

### 新的 macOS 强化：`jit-write-allowlist`*删除*的 2024-2026 年 Apple 权利`pthread_jit_write_protect_np`作为权限翻转路径。 具有此权利的应用程序不能再随意切换线程 JIT 权限； 他们必须使用`MAP_JIT + mprotect`流动。 旨在增强抵御攻击者控制的翻转的能力。 

## §3 内存安全属性

 W^X 本身并不是内存安全的——JIT 仍然会发出错误的代码。 但是 W^X **阻止代码注入**作为利用原语。 与影子堆栈和 IBT 相结合，“使用内存损坏错误将控制流重定向到攻击者选择的代码”这一类变得更加困难。 

这是 V8 沙箱意义上的 **缓解**（文件 08）：假设损坏，包含爆炸半径。 

## §4 生产状况（2026 年 5 月）

 - 每个主流 JS 引擎（V8、JSC、SpiderMonkey、Hermes）都正确实现了 W^X。 如果不这样做，将成为重大 CVE 发现。 
- 苹果硅`pthread_jit_write_protect_np`自 2020 年起在 macOS/iOS JIT 中通用。 
- 兼容二进制文件的英特尔 CET 默认开启（`/CETCOMPAT`在 Windows 上，`-fcf-protection=full`在 Linux glibc 上，用户空间可调）。 
- ARM BTI 在 Apple M 系列和 2020 年后的 ARM 服务器内核上发货； Linux 内核支持用户空间和内核的 BTI。 
-`jit-write-allowlist`：选择加入，但在 iOS 上越来越推荐。 
- 自 .NET 9 (2024) 起，.NET 运行时通过 CET 影子堆栈和 IBT 支持提供 JIT 代码。 

## §5 成本

 - **`pthread_jit_write_protect_np`切换：** 每个 JIT 补丁亚微秒。 比便宜`mprotect`。 
- **`mprotect`dance：** 每次调用约 1-10 μs； 主导微基准 JIT 编译时。 
- **CET 影子堆栈：** JIT 基准测试中报告的吞吐量成本约为 1-3%。 仅在呼叫率非常高时才有意义。 
- **CET-IBT / ARM BTI：** ~0.5% 代码大小增长（ENDBR/BTI 指令）； 性能成本接近于零。 

## §6 Mochi 适配说明

 vm3jit（MEP-40 §6.5，第 5 阶段）针对 AArch64 和 AMD64。 为了让 JIT 在 macOS、iOS 或最新的 Linux/Windows 上发布，它**必须**从第一天起就正确实现 W^X。 具体最低标准清单：

 1. **代码缓存分配`vm3jit/codecache.go`.**
 - macOS/iOS (AArch64)：`mmap(MAP_JIT)`通过系统调用包； 要求`com.apple.security.cs.allow-jit`Mochi 二进制文件 plist 中的权利。 
- Linux/Windows（AMD64 和 AArch64）：`mmap(PROT_READ|PROT_EXEC)`+`mprotect`翻转补丁。 
2. **Apple Silicon 上的每个补丁翻转。** 使用`pthread_jit_write_protect_np`通过 cgo *或* 通过直接系统调用 (`SYS_PTHREAD_JIT_WRITE_PROTECT_NP`不完全是一个系统调用——需要 Darwin libsystem）。 这是 vm3jit 在达尔文上需要 cgo 的*一个*地方，而成本是不可避免的。 MEP-41 应明确接受此范围内的 cgo 异常。 
3. **icache 失效。** 每个补丁后：`sys_icache_invalidate`关于达尔文，`__builtin___clear_cache`（gcc/clang 内在）其他地方。 在 AArch64 上，这是`dc cvau`+`dsb ish`+`ic ivau`+`isb`顺序; Go 运行时有一个助手。 
4. **ENDBR/BTI 发射。** JIT 发射的每个间接跳转目标（vtable 条目、deopt 恢复、超级操作尾部）需要`ENDBR64`(x86) 或`BTI c`/`BTI j`（AArch64）。 微小的，强制性的。 链接器选项`-z noexecstack -z relro -z now`在主机 Go 二进制文件上，加上`/CETCOMPAT`在 Windows 构建上。 
5. **影子堆栈兼容性。** 在启用 CET 的 Windows/Linux 上，JIT 调用必须推送到两个堆栈。 Go 的运行时已经为 Go 调用处理了这个问题； vm3jit 发出的调用序列必须使用标准 ABI (`call`/`bl`与正常的`ret`/`braa`）所以硬件会跟踪它们。 
6. **审核边界。** “vm3jit 安全检查表”文档，如 JSC 的文档，列出了每个代码发射站点和 W^X / IBT 义务。 可维护。 

这*确实*引入了作用域cgo（对于Darwin的pthread_jit_write_protect_np）。 另一种选择是“Mochi 不在 macOS 上提供 JIT”，这对于第 7 阶段的生产迁移来说是不可接受的。 MEP-41 应该将此称为在其他纯 Go 运行时中接受的 cgo 异常。 

## §7 MEP-41 的开放问题

 - vm3jit 在 v1 中是否需要支持 iOS？ 如果是，`jit-write-allowlist`姿势（切换与完整 MAP_JIT+mprotect）很重要。 如果不是，请明确其范围。 
- 我们如何测试 CI 中 W^X 的正确性？ 在 macOS 硬件之外很难测试“内核因权限错误而杀死我们”。 建议：每晚专门从事 Apple Silicon GitHub 运行程序的工作。 
- 每线程权限模型是否与 Go 的抢占式调度程序交互不良？ 具体来说：如果一个 Goroutine 在补丁中产生，同一操作系统线程上的另一个 Goroutine 是否会进入错误的权限视图？ 调查。 
- CET 影子堆栈假设单个线性调用堆栈。 vm3 有一个类型化的寄存器组框架模型（MEP-40 §6.4）。 JIT 发出的“机器级”调用/ret 必须仍然使用标准 x86/ARM 堆栈，并且解释器的帧必须干净地往返通过它。 
- 我们应该支持吗`--no-jit`为不允许任何 JIT 的强化部署进行构建？ 

## 来源

 - [将 JIT 编译器移植到 Apple Silicon（Apple Developer）](https://developer.apple.com/documentation/apple-silicon/porting-just-in-time-compilers-to-apple-silicon)
 - [允许执行 JIT 编译的代码权利](https://developer.apple.com/documentation/BundleResources/Entitlements/com.apple.security.cs.allow-jit)
 - [Saagar Jha — Apple 芯片 JIT 修复要点](https://gist.github.com/saagarjha/d1ddd98537150e4a09520ed3ede54f5e)
 - [Outflank — macOS JIT 内存（2026 年 2 月）](https://www.outflank.nl/blog/2026/02/19/macos-jit-memory/)
 - [Linux 内核 — CET Shadow Stack 文档](https://www.kernel.org/doc/html/next/x86/shstk.html)
 - [Synacktiv SSTIC 2025 — Windows 内核影子堆栈缓解](https://www.synacktiv.com/sites/default/files/2025-06/sstic_windows_kernel_shadow_stack_mitigation.pdf)
 - [英特尔 CET 实践（进攻性安全）](https://www.offsec.com/blog/intel-cet-in-action/)
 - [.NET 运行时 — Epic：支持 Intel CET (#47309)](https://github.com/dotnet/runtime/issues/47309)
