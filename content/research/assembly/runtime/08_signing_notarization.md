---
title: "代码签名和公证"
description: "Gatekeeper、notarytool、SmartScreen、Authenticode 以及运送桌面二进制文件的实际成本。"
tags: ["native-codegen", "runtime"]
weight: 80
date: 2026-05-18T18:15:20+07:00
---

## §1 出处

 - Apple 开发人员文档，“分发前对 macOS 软件进行公证”：https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution
 - Apple 开发者 ID 计划：https://developer.apple.com/developer-id/
 - Microsoft 可信签名（以前称为 Azure 代码签名）：https://learn.microsoft.com/en-us/azure/trusted-signing/
 - Microsoft Authenticode 签名 PE 文件：https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode
 - Moonbase，“2025 年代码签名音频插件”：https://moonbase.sh/articles/code-signing-audio-plugins-in-2025-a-round-up/
 - Reverse Society，“使用 notarytool 公证 macOS 应用程序的完整指南”：https://tonygo.tech/blog/2023/notarization-for-macos-app-with-notarytool

 ## §2 机制/功能

 三个操作系统级别的把关系统决定了用户双击下载的二进制文件时所看到的内容：

 macOS Gatekeeper 检查从浏览器或消息应用程序下载的每个可执行文件。 它强制执行：

 - 来自 Apple 颁发的证书的有效开发者 ID 应用程序签名。 
- 来自 Apple 公证服务的公证票，证明 Apple 已扫描二进制文件。 
- 强化的运行时权利（二进制文件不能注入代码、禁用内存保护等，除非明确授权）。 
- 安全时间戳。 

这`codesign`工具对二进制文件进行签名。`xcrun notarytool`将签名的二进制文件提交给 Apple，Apple 返回票证。`xcrun stapler staple`附上票证，以便 Gatekeeper 可以离线验证。`spctl --assess`验证完整的链条。 

Windows SmartScreen 使用 Microsoft 的 URL 和文件信誉数据库。 使用 EV（扩展验证）代码签名证书或通过 Microsoft 可信签名签名的二进制文件可以绕过警告。 使用常规 Authenticode 证书（更便宜的“OV”层）签名的二进制文件现在基本上没有提供任何好处，因为 Microsoft 于 2023 年 6 月更改了规则，要求使用 EV 来获得 SmartScreen 声誉。 没有签名的二进制文件会收到最响亮的警告。 

Authenticode 是底层 PE 签名格式（自 Windows NT 4.0 起）。 这`signtool`实用程序使用来自公认的证书颁发机构（DigiCert、Sectigo、GlobalSign）的证书对二进制文件进行签名。 签名作为 PE 附加到`WIN_CERTIFICATE`斑点。 

Linux：没有操作系统级别的等效项。 存在分发级签名（`rpm-sign`对于 RPM，`debsigs`对于 Debian 软件包，Arch 和 Alpine 使用每个存档签名），但下载的原始 ELF 仅受用户信任。 Snap 和 Flatpak 都有自己的签名。 

## §3 平台覆盖范围（2026 年 5 月）

 macOS：自 Catalina（2019 年 10.15 版）以来的每个 macOS 版本都需要对下载的二进制文件进行公证。 iOS / iPadOS / tvOS / watchOS / VisionOS 都需要 App Store 分发，或者仅在 macOS 上需要开发者 ID + 公证。 

Windows：SmartScreen 在 Windows 10 和 11 上默认启用。Authenticode 签名适用于 PE 二进制文件 (`.exe`,`.dll`,`.sys`,`.msi`）。 

Linux：每个发行版都有自己的包签名。 对于松散的二进制文件，不需要签名（并且不显示操作系统对话框）。 AppImage、Snap、Flatpak 都有自己的签名语义。 

## §4 当前状态（2026 年 5 月）

 macOS 公证：

 -`notarytool`被取代`altool`2023 年 11 月 1 日。`altool`不再接受投稿。 
- 新提交现在需要强化运行时。 
- 应用程序和安装程序包需要装订，但对于未捆绑的命令行二进制文件则无法装订。 CLI 二进制文件经过公证，但无法装订票据； 网守在线检查它们。 
- 典型的公证周转时间：5 分钟以内。 Apple 端偶尔出现中断（根据 Apple 开发者论坛报告，2026 年 2 月出现了数小时的延迟）。 
- Apple 开发者计划会员资格：每年 99 美元。 需要开发者 ID 证书。 

Windows 签名：

 - 自 2023 年 6 月起，SmartScreen 声誉需要 EV 代码签名。 
- EV 证书需要符合 FIPS 140 2 级的硬件令牌 (HSM)。这禁止传统类型的全云 CI 签名。 
- Microsoft 可信签名 (https://learn.microsoft.com/en-us/azure/trusted-signing/) 是 Microsoft 基于云的替代方案：签名在 Azure 中进行，无需硬件令牌，价格较低（每月 9 至 100 美元）。 
- 可信签名资格：具有三年或以上可验证业务历史的美国和加拿大组织； 还有这些地区的个体开发商。 
-`jsign`(https://github.com/ebourg/jsign) 是一个基于 Java 的开源签名器，支持来自 Linux 和 macOS CI 主机的可信签名。 

Linux：

 - 基于 RPM 的发行版使用 GPG 签名，并由`dnf`/`yum`。 
- Debian 使用 GPG 签名，经过验证`apt`/`dpkg`。 
- AppImage 可以使用 GPG 进行签名，但大多数都不能。 
- Snap 和 Flatpak 都有自己的执行方式。 

## §5 Mochi 的工程成本

 发送给最终用户的 Mochi 二进制文件需要解决这个问题：

 苹果系统：

 - Mochi发行版本身需要Apple Developer ID + 公证。 成本为 99 美元/年，加上建立签约管道的工程时间。 
- 对于 Mochi-COMPILED 用户二进制文件：我们无法代表用户签名。 用户要么有自己的开发者 ID，要么他们的二进制文件未签名（并且只能由用户自己通过“无论如何打开”或`xattr -d com.apple.quarantine`）。 
- 麻糬可以运送`mochi build --sign --notarize`包裹的帮手`codesign`和`notarytool`对于拥有自己的凭据的用户。 

窗户：

 - 同样的故事。 Mochi 工具链应针对 SmartScreen 进行 EV 签名或可信签名签名。 
- 对于用户构建的二进制文件，记录路径（signtool 或 jsign）。 

Linux：

 - Mochi 分发：可选择提供签名`.rpm`和`.deb`与原始 tarball 一起打包。 
- 用户二进制文件：操作系统级别不需要任何东西。 

Cosmopolitan / APE 双星（参见`runtime/03_cosmopolitan_libc.md`）最痛的是签名痛。 多语言格式不是一个干净的 Mach-O 包，因此公证很尴尬。 Cosmo 用户通常会分发“Linux 首先，在 Mac 上运行作为奖励”，而不是签署 macOS Gatekeeper。 

## §6 Mochi 适配说明

 Mochi的签名故事：

 1. Mochi 工具链发行版：投资 Apple Developer ID（99 美元/年）和 Microsoft Trusted Signing（约 10 美元/月）。 发送签名的二进制文件。 如果我们希望用户在没有警告的情况下安装 Mochi，这是强制性的。 
2. 提供`mochi build --sign --notarize`作为平台工具的薄包装。 用户提供自己的证书。 
3. 记录手册`codesign`/`notarytool`/`signtool`流入`docs/distribution.md`。 
4. 提供 CI 示例（GitHub Actions、GitLab CI），展示如何使用托管密钥进行签名。 
5.相关Mochi文件：新增`tools/sign`包，搭配`tools/cosmo`用于替代 APE 流程。 

Mochi 项目本身面临一个元问题：谁持有签名密钥？ 建议：该项目的发布工程师（目前是一个小团队）将 EV 代币和 Apple Developer 密钥保存在 HSM 中。 

## §7 MEP-42 的开放问题

 - 我们是否为 macOS 和 Windows 发布已签名的 Mochi 版本？ 建议：是的，这是赌注。 
- 我们为Mochi用户提供免费签名服务吗？ 可能不会（苹果和微软会认为这是滥用）。 
- 我们是否推荐特定的 CA？ Microsoft 可信签名是 Windows 上最便宜的途径。 DigiCert 和 Sectigo 是既定的选择。 
- 对于 Linux，我们是否使用 GPG 签署 tarball 并发布密钥？ 推荐：可以，成本低。 
- 对于 Cosmopolitan 输出，我们要告诉 macOS 用户什么？ “右键单击，打开”是实际的答案。 

资料来源：
 - [Apple：分发前对 macOS 软件进行公证](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)
 - [Apple 开发者 ID](https://developer.apple.com/developer-id/)
 - [微软可信签名](https://learn.microsoft.com/en-us/azure/trusted-signing/)
 - [Microsoft：PE 文件的 Authenticode 签名](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode)
 - [Moonbase：2025 年的代码签名音频插件](https://moonbase.sh/articles/code-signing-audio-plugins-in-2025-a-round-up/)
 - [逆向社会：notarytool指南](https://tonygo.tech/blog/2023/notarization-for-macos-app-with-notarytool)
 - [DigiCert：Mac 开发人员代码签名（2026 年指南）](https://comparecheapssl.com/digicert-code-signing-for-mac-developers-a-complete-guide/)
