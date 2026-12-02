# NeLua_æs

> 一个面向 Android、由 AI 深度参与开发的实验性游戏引擎。 · An experimental, AI-assisted game engine for Android.

[中文](#中文) · [English](#english)

---

## 中文

### 项目简介

NeLua_æs 是一个开源的实验性游戏引擎项目，计划优先面向 Android。项目仍处于早期阶段，技术选型和实现可能继续变化；当前仓库内容不代表所有规划都已实现。

项目计划涉及 Java Android 宿主、C++/NDK 引擎核心、Nelua、raylib 和 Tiny C Compiler（tcc）。

### 当前仓库结构

目前仓库中包含项目说明和许可证文件、第三方 raylib 源码，以及若干以 ZIP 形式上传的源码/资源归档。归档文件尚未全部核对和展开，因此这里不把规划中的 `android/`、`engine/`、`scripts/`、`docs/` 目录描述为已经存在。

| 路径 | 内容 |
| --- | --- |
| `third_party/raylib/` | raylib 第三方源码及其上游文件 |
| `third_party/` 下的 ZIP 文件 | 第三方或项目依赖归档；使用前请核对内容和许可证 |
| 根目录 ZIP 文件 | 待确认用途的项目归档；请勿在未检查前删除 |
| `LICENSE` | 本项目原创内容的 CC0 1.0 许可 |
| `THIRD_PARTY_LICENSES.md` | 第三方依赖许可证说明 |

### 许可证

- 本项目原创内容采用 **CC0 1.0 Universal**，见 [`LICENSE`](LICENSE)。
- 第三方依赖不适用 CC0；请遵守各自许可证，见 [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md)，并保留依赖目录中的原始许可文件。

### 参与

欢迎提出建议、报告问题或贡献代码。请参阅 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

### 致谢

感谢 Nelua、raylib、tcc 以及所有开源作者；也感谢朋友 mjrrc 和参与项目开发的 AI 工具。

---

## English

### About

NeLua_æs is an experimental open-source game-engine project intended to target Android first. It is at an early stage, and planned features and technology choices may change. The repository contents do not imply that every planned component has been implemented.

The planned stack includes a Java Android host, a C++/NDK engine core, Nelua, raylib, and Tiny C Compiler (tcc).

### Current repository layout

The repository currently contains project documentation and license files, raylib source under `third_party/raylib/`, and several source/resource archives uploaded as ZIP files. The archives have not all been reviewed or extracted, so planned directories such as `android/`, `engine/`, `scripts/`, and `docs/` are not listed as existing directories here.

| Path | Contents |
| --- | --- |
| `third_party/raylib/` | Third-party raylib source and upstream files |
| ZIP files under `third_party/` | Third-party or project dependency archives; review contents and licenses before use |
| ZIP files at the repository root | Archives whose purpose still needs confirmation; do not delete without inspection |
| `LICENSE` | CC0 1.0 license for original project content |
| `THIRD_PARTY_LICENSES.md` | Third-party license notes |

### License

- Original project content is released under **CC0 1.0 Universal**; see [`LICENSE`](LICENSE).
- Third-party dependencies are not covered by CC0. Follow their own licenses and preserve their original license files; see [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md).

### Contributing

Suggestions, bug reports, and contributions are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).
