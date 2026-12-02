# 贡献指南 / Contributing

## 我们的精神

这是一个「我不乐意，我行我上」的项目：**你完全可以不跟我们合作，直接把项目拿走做自己的版本**，不需要任何许可。我们同样欢迎你回来提 issue / PR。

## 如何参与

- **Bug / 建议**：开 issue，尽量说明复现步骤或想法。
- **代码**：fork 后开 PR，保持小而聚焦，说清「为什么」。

## 许可约定（重要）

- 本仓库**原创内容**统一采用 **CC0 1.0**（见 [`LICENSE`](LICENSE)）。提交 PR 即表示你同意你的贡献也以 **CC0 1.0** 释出。
- 新增源文件建议在文件头加 SPDX 标识：
  - Java：`// SPDX-License-Identifier: CC0-1.0`
  - C / C++：`// SPDX-License-Identifier: CC0-1.0`
  - Nelua：`-- SPDX-License-Identifier: CC0-1.0`
- **不要**把第三方代码直接混入原创目录；请放到 `third_party/` 并保留其原许可证，同时在 [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md) 登记。

## 提交信息

建议用简洁的祈使句，说明变更动机。例如：`add: engine bootstrap doc`。

## 行为

保持友善，就事论事。
