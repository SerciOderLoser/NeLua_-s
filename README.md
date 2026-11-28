# NeLua_-s
这是一个用AI制作的项目
This is a project made with AI.

> 一个面向 Android 的实验性游戏引擎。制作者：AI。 · An experimental Android-first game engine. Made by AI.

[中文](#中文) · [English](#english)

---

## 中文

### 这是什么

NeLua_æs 是一个开源的游戏引擎项目，优先面向 Android。用 **Java** 编写 Android 宿主与桥接层，用 **C++（Android NDK）** 编写引擎核心，用 **Nelua** 编写脚本与工具链，集成 **raylib**（图形 / 输入）与 **tcc**（轻量 C 编译器）。

目前已在真机（鸿蒙 4 / ARM64）与模拟器（x86_64）上跑通全链路：Nelua 脚本 → C → 编译 → 引擎窗口、触摸、音频、中文/全角字体渲染。

> 项目仍处于实验阶段。请把它当作一个正在生长的想法，而不是成品。

### 先把话说透（这次更直白）

- **制作者就是 AI。** 工程搭建、代码编写、构建、调试、排障，几乎全部由 AI（AtomCode 工作台 / GLM）完成。
- **人类作者（Serci）做的事**：提需求、反馈运行情况、报告"哪里出异常了"。为什么能报告得准？因为异常文本是 AI 分析的，原因也是 AI 查的——Serci 本人读不懂这些代码，Java 和 C++ 都正在学。
- **眼高手低，想做很多、能做的很少**——所以这个项目从头到尾就在等一个"我不乐意，我行我上"的人。

### 「我不乐意，我行我上」

**能直接拿走，做你自己的版本。这是这个项目存在的目的之一。**

你可以 fork、改名、删掉我们、闭源、商用、做成你自己的发行版——不用问，也不用署我们的名。我们**完全不要求**保留出处。

唯一需要遵守的，是第三方依赖各自的许可证（见 `THIRD_PARTY_LICENSES.md`）。

### 为什么是 Android

因为 Android 最容易传播：一个 APK 发出去朋友就能装。作者靠手机上的各种编程软件结识了几位特别的朋友，也是靠这种"广度优先"——所以这个项目选择从最容易碰到人的那条路开始。

### 名字由来

`NeLua_æs` = **NeLua**（Nelua 语言）+ **æ**（蹭一蹭朋友的「AE」）+ **s**（作者网名 **Serci**，也可指 **Studio**）。

### 许可证

- **本项目原创内容**：**CC0 1.0 Universal**（公有领域奉献）。见 `LICENSE`。
- **第三方依赖**：保留各自原许可证，**不适用** CC0。清单见 `THIRD_PARTY_LICENSES.md`。

### 接手指南

- 桌面端命令行工具链为主力（JDK 17+、Android SDK/NDK、CMake、Ninja、Gradle），不需要 Android Studio 图形界面。
- 本仓库（GitHub）主要是展示与分发；开发历史在 [GitCode 仓库](https://gitcode.com/gcw_EP9Z2T15/nelua-aes.git)。
- 想接手就 fork 走，issue/PR 不保证响应，请以 fork 为准。

---

## English

### What is this

**NeLua_æs** is an experimental, Android-first game engine. Java for the Android host / bridge, C++ (NDK) for the engine core, Nelua for scripting, with raylib and tcc integrated. The full chain (Nelua script → C → build → engine window, touch, audio, CJK font rendering) runs on a real device (HarmonyOS 4 / ARM64) and on an x86_64 emulator.

> Experimental. Treat it as an idea in progress, not a finished product.

### Full disclosure (even blunter this time)

- **The maker is AI.** Almost all engineering, code, builds, debugging and troubleshooting were done by AI (AtomCode workbench / GLM).
- **What the human author (Serci) does**: make requests, report runtime behavior, say "something threw an error." Why are those reports any good? Because the AI analyzed the error text and found the cause — Serci honestly cannot read this code and is still learning Java and C++.
- **Eyes high, hands low** — wants to build a lot, can do very little. Which is exactly why this project exists, waiting for someone who'll say "if you don't like it, do it yourself" — and actually do it.

### Take it, it's yours

Fork, rename, remove us, close the source, sell it, ship your own distro — no permission needed, **no attribution required**. Only respect each third-party dependency's own license (`THIRD_PARTY_LICENSES.md`).

### Why Android

Because Android is the easiest way to reach people: send an APK, a friend can install it. The author met a few special friends through the many programming apps on phones — this project starts from the path most likely to be seen.

### License

- **Original content**: **CC0 1.0 Universal** (public domain dedication). See `LICENSE`.
- **Third-party dependencies**: keep their own licenses, **not** covered by CC0. See `THIRD_PARTY_LICENSES.md`.

### How to take over

- Desktop command-line toolchain (JDK 17+, Android SDK/NDK, CMake, Ninja, Gradle); no Android Studio GUI needed.
- This GitHub repo is mainly for showcase & distribution; development history lives at the [GitCode repo](https://gitcode.com/gcw_EP9Z2T15/nelua-aes.git).
- To take over, fork it. Issues/PRs may not get responses — forking is the way.

---

### Acknowledgements

- Thanks to my friend **mjrrc** — the `æ` in the name comes from their project **AE**.
- Thanks to **GLM** (Zhipu AI) — deeply involved in development via the AtomGit workbench.
- Thanks to Nelua, raylib, tcc, and all open-source authors.
  
###
