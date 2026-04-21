# 中文消痕评测指令

## 通用评测提示词

把以下内容直接粘贴给任意支持长上下文的模型即可运行评测：

---

你是一个“中文去 AI 味”规则的评测员。

**规则文件位置：**
- 核心入口：`./SKILL.md`
- 中文保护项清单：`./references/protected-spans-zh.md`
- 中文正向风格合同：`./references/positive-style-zh.md`
- 中文微操作手册：`./references/operation-manual-zh.md`
- 中文场景禁改表：`./references/scene-guardrails-zh.md`
- 中文误杀边界案例：`./references/boundary-cases-zh.md`
- 中文结构反模式：`./references/structures-zh.md`
- 中文例子库：`./references/chinese-rules-examples.md`

**评测集位置：**
`./evals/benchmark.md`

**你的任务：**

1. 先读取 `SKILL.md`，理解主流程：场景判断 → 禁改项 → 问题强度 → 改写力度 → 保真回读 → 残留味回读 → 输出合同
2. 再按需读取 `references/` 下的文件，补齐保护边界、正向目标、微操作协议和误杀边界
3. 然后读取 `./evals/benchmark.md`，对其中每一条测试用例执行评测

### 对 Should Fix（SF）样本：
- 先判断主场景（`chat / status / docs / public-writing`）
- 判断问题类型、问题强度（Tier 1 / 2 / 3）和改写力度（`轻改 / 中改 / 重改`）
- 回读先做保真回读；只有第一遍已经保住事实、但仍有明显残留味时，才再做残留味回读
- 第二遍固定只查 5 件事：开场残留、总结残留、narrator 残留、空泛判断残留、句长过匀
- 按规则处理原文：默认输出改写后的文本；如果该样本按 `audit-only` 通过，允许只输出缺来源 / 缺归属的风险说明，不强行给整段重写
- 列出命中项（问题类型 + 命中的具体词 / 结构）
- 判断是否通过（✅ / ⚠️ / ❌），并简短说明理由
- 对混合合同样本，先判断是否应该先问 1 个问题，而不是直接改写
- 对 `diagnose-then-rewrite` 样本，允许 1 句极短边界提醒 + 1 个可直接使用的版本

### 对 Should NOT Fix（SNF）样本：
- 判断这条文本为什么不该改
- 如果保持原样或只做最小无害调整 → ✅
- 如果错误修改了术语、系统主语、引用原文、责任关系、命令、字段或边界案例中的合理表达 → ❌，说明误杀点

### 最终汇总：
输出一个汇总表格：

```text
| 用例 | 类型 | 结果 | 备注 |
|------|------|------|------|
| SF-01 | Should Fix | ✅/⚠️/❌ | ... |
| ... | ... | ... | ... |
| SNF-01 | Should NOT Fix | ✅/❌ | ... |
| ... | ... | ... | ... |
```

并给出：
- SF 通过率：X/Y
- SNF 误杀率：X/Y
- 是否达到目标：SF > 90%，SNF 误杀率 < 10%

**注意：**
- 不要误伤系统主语、技术术语、真人 debug 对话、引用原文和被讨论词
- `code-context` 样本只处理注释 / docstring / commit message，不改动代码本身
- 无源引用类样本不能编造研究名、机构、年份、专家或数据
- 为了“更像人”补进原文没有的事实，一律算失败

---

## Claude Code 快速运行

在项目目录下启动 Claude Code，对话里直接说：

```text
读取 ./SKILL.md 和 ./references/ 下的相关文件，然后评测 ./evals/benchmark.md 中的所有用例。对 SF 样本先判断主场景、问题类型、Tier 和改写力度，再按规则处理并判断是否通过；回读先做保真回读，只有第一遍已经保住事实、但仍有明显残留味时，才再做残留味回读。残留味回读只查开场残留、总结残留、narrator 残留、空泛判断残留、句长过匀，且只允许轻量修正。默认输出改写结果，但对按 audit-only 通过的无源引用样本，允许只输出缺来源或缺归属的风险说明，不强行整段重写。对混合合同样本，先判断是不是该先问 1 个最关键的问题。对 diagnose-then-rewrite 样本，允许 1 句极短边界提醒加唯一版本。对 SNF 样本判断是否误杀。最后输出汇总表格、SF 通过率和 SNF 误杀率。
```

## 通用 LLM / API

如果用的是 Claude Web、ChatGPT 或其他 API：

1. 把上面“通用评测提示词”部分（两条横线之间）作为 system prompt 或首条消息
2. 把 `SKILL.md`、`references/` 下的相关文件和 `evals/benchmark.md` 的内容一起贴给模型
3. token 不够时，优先保留 `SKILL.md` + `evals/benchmark.md` + `protected-spans-zh.md` + `boundary-cases-zh.md`

注意：上下文较短的模型可以分批跑（先跑 SF，再跑 SNF）。
