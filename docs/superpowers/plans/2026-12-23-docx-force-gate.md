# docx 拦截点（force 门）实施计划

> **给执行者：** 用 superpowers:subagent-driven-development（推荐）或 superpowers:executing-plans 逐任务执行。步骤用 `- [ ]` 勾选跟踪。

**目标：** 用户用 `betteroffice_open` 打开 `.docx` 时，默认拦下并提示改用 SuperDoc；带 `force: true` 才放行。只读与编辑一律拦。

**架构：** 在 `betteroffice_open` 的工具层（`src/tools.ts`）加一个纯判断，不进 `src/tasks.ts`、不碰 MCP 客户端。`.xlsx` / `.pptx` 完全不受影响。

**技术栈：** TypeScript + node:test，构建走现有 tsc。

**设计稿：** 本计划即简短设计稿（见下「决策」），并记录在 `docs/superpowers/specs/2026-12-23-docx-superdoc-design.md`。

## 背景与决策（已与用户确认）

- 为什么要拦：BetterOffice 对 docx 的读写不完整，公式（OMML）、图片等不少内容读不出来或会丢信息；编辑能力也只到文本级。
- **只读也拦**（用户明确要求）：只读同样会漏掉公式与图片。
- `force` 语义：只绕过「建议改用 SuperDoc」这一条。**不绕过** `--root`、编辑副本机制、`replace` 的 `confirm` 与宿主二次确认。
- 不改 `backend` 字段：等 SuperDoc 后端落地时随那个改动一起加。
- 不改 `.xlsx` / `.pptx`，不需要 `force`。

## 全局约束

- 错误码用 `docx-needs-force`，`status: 400`（用户侧可纠正）。
- 文件类型判断只看 `ResolvedDoc.ext`，不自己解析扩展名。
- 提示必须在**创建任务之前**抛出：不 spawn、不建工作文件夹、不留临时目录。
- 文案为中文，且能让 agent 行动（要说明「带 force:true 重开」）。

## 要改的文件

- 修改：`src/paths.ts` —— 放纯函数 `docxNeedsForce(ext: DocExt, force: unknown): boolean`，与 `DocExt` 同处，避免循环依赖。
- 修改：`src/tools.ts` —— `open` 的 execute 里调用它；参数表加 `force`；描述补一句。
- 测试：`test/paths.test.ts` 加单元用例；`test/tools.test.ts` 加工具层用例。

## Review Focus

1. 拒绝时是否真的**没有副作用**（不 spawn、不建目录）——比文案对不对更重要，最容易漏测。
2. `.docx` 大写后缀 `A.DOCX` 是否也被拦（应拦，`paths.ts` 已 `toLowerCase()`）。
3. `force` 传了非 `true` 的值（`"true"`、`1`、`"yes"`）是否**仍然拦**——只有布尔 `true` 算数。
4. 只读路径（`mode:"read"`）是否同样被拦。
5. 错误消息里带上原路径，用户能立刻知道是哪份文档。

---

### 任务 1：`docxNeedsForce` 纯函数

**文件：**
- 修改：`src/paths.ts`（`DocExt` 定义附近）
- 测试：`test/paths.test.ts`

**接口：**
- 产出：`export function docxNeedsForce(ext: DocExt, force?: boolean): boolean`
  —— 仅当 `ext === '.docx'` 且 `force !== true` 时返回 `true`。

- [ ] **步骤 1：写失败测试**

```ts
import { docxNeedsForce } from '../src/paths.js'

test('docxNeedsForce：docx 未带 force 时为 true', () => {
  assert.equal(docxNeedsForce('.docx'), true)
  assert.equal(docxNeedsForce('.docx', false), true)
})

test('docxNeedsForce：docx 带 force 时为 false', () => {
  assert.equal(docxNeedsForce('.docx', true), false)
})

test('docxNeedsForce：xlsx 与 pptx 永远为 false', () => {
  assert.equal(docxNeedsForce('.xlsx'), false)
  assert.equal(docxNeedsForce('.pptx'), false)
})
```

- [ ] **步骤 2：运行测试确认失败**

运行：`npm test -- test/paths.test.ts`
预期：FAIL，报 `docxNeedsForce is not a function`（或导入失败）。

- [ ] **步骤 3：实现**

```ts
/**
 * BetterOffice 对 docx 的读写不完整（公式、图片等会丢），编辑也只到文本级；
 * 默认建议改用 SuperDoc，只有调用方显式 force 才放行。
 */
export function docxNeedsForce(ext: DocExt, force?: boolean): boolean {
  return ext === '.docx' && force !== true
}
```

- [ ] **步骤 4：运行测试确认通过**

运行：`npm test -- test/paths.test.ts`
预期：PASS，且全文件无失败。

- [ ] **步骤 5：提交**

```bash
git add src/paths.ts test/paths.test.ts
git commit -m "feat: 增加 docxNeedsForce 判断 docx 是否需要 force"
```

---

### 任务 2：`betteroffice_open` 接入拦截点

**文件：**
- 修改：`src/tools.ts:81-116`（`open` 定义）
- 测试：`test/tools.test.ts`

**接口：**
- 消费：任务 1 的 `docxNeedsForce(ext, force)`。
- 产出：`betteroffice_open` 新增可选参数 `force?: boolean`；抛出 `DomainError('docx-needs-force', …)` 且 `status: 400`。

- [ ] **步骤 1：写失败测试**

```ts
test('open 打开 docx 时默认拦下并提示 force', async () => {
  let opened = 0
  const registry = makeRegistry({
    open: async () => {
      opened += 1
      return { ...record, doc: { ...record.doc, ext: '.docx' } } as unknown as TaskRecord
    },
    get: () => ({ ...record, doc: { ...record.doc, ext: '.docx' } }) as unknown as TaskRecord,
  })
  ...
})
```

> 注：拦截发生在 `registry.open` 之前，因此这一致性由「`opened` 计数仍为 0」证明。真实实现里 `docxNeedsForce` 只接 `ResolvedDoc.ext`；工具层拿不到 `ResolvedDoc`，所以**实际拦截点放在 `src/tasks.ts` 的 `open()` 内、`resolveDocument` 之后、任何副作用之前**，不放在 `tools.ts`。详见步骤 3 修订。

- [ ] **步骤 3（修订）：实现位置改到 `src/tasks.ts`**

`tools.ts` 只有 `path` 字符串，解析前不知道扩展名；在 `tools.ts` 里重复一次扩展名判断会和 `paths.ts` 的 `SUPPORTED` 校验脱节。正确位置是 `TaskRegistry.open()`：

```ts
async open(_scope, sessionId, input) {
  await deps.awaitRecovery?.()
  const mode = input.mode ?? 'read'
  const doc = await deps.resolveDocument(input.path, input.cwd)
  if (docxNeedsForce(doc.ext, input.force)) {
    throw new DomainError('docx-needs-force', docxForceMessage(doc.absPath), { status: 400 })
  }
  // …原有流程不变
}
```

`OpenInput` 加 `force?: boolean`。`tools.ts` 的 `open.execute` 把 `args.force === true` 传进去，参数表加 `force` 描述。

- [ ] **步骤 2：运行测试确认失败**

运行：`npm test -- test/tools.test.ts test/tasks.test.ts`
预期：FAIL（`docxNeedsForce` 未被 tasks 调用 / 拦截未发生）。

- [ ] **步骤 4：运行测试确认通过**

运行：`npm test`
预期：全部 PASS。

- [ ] **步骤 5：提交**

```bash
git add src/tasks.ts src/tools.ts test/tasks.test.ts
git commit -m "feat: docx 打开默认提示改用 SuperDoc，force:true 放行"
```
