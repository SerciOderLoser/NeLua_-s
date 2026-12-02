# NeLua_æs

> 一个面向 Android、由 AI 深度参与开发的实验性游戏引擎。 · An experimental, AI-assisted game engine for Android.

**仓库标识 / Repo ID:** `nelua-aes` ｜ **显示名 / Display name:** `NeLua_æs`

[中文](#中文) · [English](#english)

---

## 中文

### 这是什么

NeLua_æs 是一个开源的游戏引擎项目，优先面向 Android。它计划用 **Java** 编写 Android 宿主与桥接层，用 **C++（Android NDK）** 编写高性能引擎核心，用 **Nelua** 编写脚本与工具链，并探索集成 **raylib**（图形 / 输入）、**tcc**（轻量 C 编译器）等组件。

> ⚠️ 项目处于极早期阶段，很多规划尚未落地。请把它当作一个正在生长的想法，而不是成品。

### 关于「能不能直接拿走，做你自己的版本」

**能。这个项目就是给这种用法准备的。**

你可以 fork、改名、删掉我们、闭源、商用、做成你自己的发行版——不用问，也不用署我们的名。我们**完全不要求**保留出处。

唯一需要遵守的，是第三方依赖各自的许可证（见 [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)）。

一句话：**这是一个「我不乐意，我行我上」的项目。**

### 名字由来

`NeLua_æs` = **NeLua**（Nelua 语言）+ **æ**（蹭一蹭朋友的「AE」）+ **s**（作者网名 **Serci**，也可指 **Studio**）。

### 技术栈（规划中）

| 层 | 语言 / 技术 | 说明 |
| --- | --- | --- |
| Android 宿主与桥接 | Java | 安卓应用层、JNI 胶水 |
| 引擎核心 | C++ (Android NDK) | 高性能核心逻辑与渲染 |
| 脚本 / 工具链 | Nelua | Lua 语法的系统级脚本 |
| 图形 / 输入 | raylib | 计划采用的跨平台游戏库 |
| 即时编译 | tcc (Tiny C Compiler) | 计划用于 Nelua 编译链 |

### 许可证

- **本项目原创内容**（引擎代码、脚本、文档、示例、素材等）：**CC0 1.0 Universal**（公有领域奉献）。见 [`LICENSE`](LICENSE)。
- **第三方依赖**：保留各自原许可证，**不适用** CC0。清单见 [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)，详情见 [`docs/licensing.md`](docs/licensing.md)。

### 目录结构

```
android/      Java 层（Android 宿主 / 桥接）
engine/       C++ 核心（NDK 构建）
scripts/      Nelua 脚本 / 工具链
third_party/  第三方依赖（各自保留原协议）
docs/         架构与协议文档
```

### 开发环境

开发以**桌面端命令行工具链为主力**(无需 Android Studio 图形界面),移动端的
[**CodeOnTheGo**](https://github.com/itsaky/AndroidIDE) 早期曾用于验证,目前已闲置;
手机现在只负责安装 APK 做真机测试。

**桌面端(Windows / Linux)**

| 工具 | 用途 |
| --- | --- |
| Git | 版本管理、仓库同步 |
| JDK 17+ | Java 编译与 Gradle 运行时 |
| Android SDK（cmdline-tools） | `sdkmanager` 管理 SDK 组件与构建工具 |
| Android NDK + CMake + Ninja | `engine/` C++ 核心的交叉编译 |
| Gradle（项目自带 `gradlew`） | APK 构建与测试 |
| adb（Platform-tools） | 向模拟器 / 真机安装 APK、抓 logcat |

- 语言：Java（Android）、C++（NDK）、Nelua。
- 部分开发借助 AI（目前来自 AtomGit 工作台 / AtomCode）完成：工程搭建、代码迁移、构建与验证脚本均可在终端由 AI 代为执行；最终的真机运行验证仍需人工安装 APK 确认。

### 项目状态与一点点坦白

这是一个 **AI 深度参与** 的项目，项目发起人（Serci）对相关技术的接触程度还不算高，很多东西是在边做边学。因此代码、文档和规划可能不完善、会反复调整。欢迎包容、指正与共建。

### 参与

欢迎 fork、提 issue、提 PR。详见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

### 致谢

- 感谢朋友 **mjrrc** —— 名字里的 `æ` 来自其项目 **AE**。
- 感谢 **GLM**(智谱)—— AI 深度参与开发,来自 AtomGit 工作台、CodingPlan 与智谱清言。
- 感谢 Nelua、raylib、tcc 以及所有开源作者。

---

## English

### What is this

**NeLua_æs** is an open-source game engine project, Android-first. It plans to use **Java** for the Android host / bridge layer, **C++ (Android NDK)** for the high-performance core, **Nelua** for scripting and tooling, and to explore integrations such as **raylib** (graphics / input) and **tcc** (Tiny C Compiler).

> ⚠️ Extremely early stage. Treat it as an idea in progress, not a finished product.

### Can you just take it and make your own version?

**Yes. This project is made for exactly that.**

Fork it, rename it, remove us, close the source, sell it, ship your own distro — no permission needed, and **no attribution required**. We ask for nothing in return.

The only thing you must respect is each third-party dependency's own license (see [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)).

In one line: **this is an "if you don't like it, do it yourself" project.**

### Name

`NeLua_æs` = **NeLua** (the Nelua language) + **æ** (a nod to a friend's "AE") + **s** (author **Serci**, also for **Studio**).

### Tech stack (planned)

| Layer | Language / Tech | Notes |
| --- | --- | --- |
| Android host & bridge | Java | App layer, JNI glue |
| Engine core | C++ (Android NDK) | High-performance core & rendering |
| Scripting / tooling | Nelua | Lua-syntax systems scripting |
| Graphics / input | raylib | Planned cross-platform game library |
| JIT compilation | tcc (Tiny C Compiler) | Planned for the Nelua toolchain |

### License

- **Original content** of this project (engine code, scripts, docs, examples, assets): **CC0 1.0 Universal** (public domain dedication). See [`LICENSE`](LICENSE).
- **Third-party dependencies**: keep their own licenses, **not** covered by CC0. See [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) and [`docs/licensing.md`](docs/licensing.md).

### Repository layout

```
android/     Java layer (Android host / bridge)
engine/      C++ core (NDK build)
scripts/     Nelua scripts / toolchain
third_party/ Third-party deps (each keeps its own license)
docs/        Architecture & licensing docs
```

### Status & a bit of honesty

This is an **AI-assisted** project. The maintainer (Serci) is still learning the stack, so code, docs and plans may be incomplete and will change. Patience, corrections and contributions are welcome.

### Contributing

Fork, open issues, send PRs. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

### Acknowledgements

- Thanks to my friend **mjrrc** — the `æ` in the name comes from their project **AE**.
- Thanks to **GLM** (Zhipu AI) — deeply involved in development via the AtomGit workbench, CodingPlan, and the Zhipu app.
- Thanks to Nelua, raylib, tcc, and all open-source authors.
