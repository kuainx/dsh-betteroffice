# docx 拦截点（force 门）设计稿

日期：2026-12-23
状态：用户已确认（选项：只读也拦；先做门，再给 SuperDoc 计划）

## 意图

BetterOffice 对 docx 的读写不完整：公式（OMML）、图片等不少内容读不出来或会丢信息，编辑能力也只到文本级。SuperDoc 的结构化 Document API 覆盖面明显更好。在 SuperDoc 后端落地之前，先用一个「拦截 + 提示」让 agent 和用户知道有更好的路。

## 目标

- 用 `betteroffice_open` 打开 `.docx`（只读与编辑都算）时，默认拒绝并提示改用 SuperDoc。
- `force: true` 放行，走完全相同的既有安全流程。

## 非目标

- 不实现 SuperDoc 后端（单独排期）。
- 不改 `.xlsx` / `.pptx`。
- 不加 `backend` 字段（等 SuperDoc 后端一起加）。

## 反目标

- 拦截时产生任何副作用（spawn 子进程、建工作文件夹、留临时目录）。
- `force` 变成绕过安全边界的后门。

## 决策

| 决策 | 理由 |
| --- | --- |
| 只读也拦 | 只读照样漏公式与图片 |
| 拦截点在 `TaskRegistry.open()`，`resolveDocument` 之后 | 工具层只有路径字符串；在 `paths.ts` 之外重复解析扩展名会和 `SUPPORTED` 校验脱节 |
| 错误码 `docx-needs-force`，`status: 400` | 用户侧可纠正 |
| `force` 只认布尔 `true` | 避免 `"true"` / `1` 这类误放行 |
| `force` 不绕过 `--root`、副本机制、`replace` 的 `confirm` | 安全边界与「用哪个后端」无关 |

## 文案

> 这是 Word 文档（.docx）。BetterOffice 对 docx 的读写不完整：公式、图片等不少内容读不出来，编辑能力也只到文本级。建议改用 SuperDoc 处理 docx；确定要用 BetterOffice 就带 `force: true` 重开。

## 待办

SuperDoc 后端：用户自装 / 页面安装沿用现有 installer；不写进本插件 `dependencies`（避免分发 AGPL 代码）；安装确认与 README 中写明版本、AGPL-3.0 与源码地址。
