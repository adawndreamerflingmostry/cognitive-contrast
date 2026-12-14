# 认知造影 · Cognitive Contrast

> 一个把「你怎么处理陌生结构」显影成 **AI 讲解参数** 的实验性测试。

**不是**人格测试，**不是** IQ，**不是**「视觉型／听觉型」。它只测一件事：
把一种陌生结构换成自己的表达时，你会**稳定丢掉哪几类关系**；以及 AI 讲到这些地方时该怎么做。

**在线试玩**（约 20 分钟，桌面浏览器）：
https://adawndreamerflingmostry.github.io/cognitive-contrast/

---

## 它想解决什么

自学的人大量依赖 AI 讲题。同一个知识点，AI 对所有人用同一种讲法，而每个人能接住的形式不一样。

这个项目想做的事：**先测出一份「思维参数」，再让 AI 按这份参数把难内容拆成这个人能接住的小步**（\"嚼碎\"），而不是给人贴一个\"你是 XX 型\"的标签。

测试只是第一块：它不负责嚼，只负责告诉 AI —— **从哪种形式进、在哪一步停、能跳多远、卡住时怎么处理。**

## 它现在是什么状态（先看这个）

- **v0.3，未验证的原型。** 没有重测信度、没有 A/B/C/D 对照、没有大样本。
- 只试测过 **1 次**。这次试测发现 2 道题有歧义、4 个判读 bug，已修（见 `docs/pilot-01.md`）。
- 3~5 人的可用性测试**还没做**。
- 它**不**测 IQ、人格、能力排名；不主张学习风格匹配。
- 它产出的是**暂定的工作假设**，不是「你是谁」；每条结论都带证据和状态，允许被推翻。

> 这个项目的合理承诺是「中等增益、低边际成本」，不是「大幅提升」。
> 它是否真的让学习变快，要等对照实验；目前没有证据。

## 它怎么工作（60 秒版）

1. **操作 K-7B**：一台虚构机器，规则不告诉你，自己试到连续处理 3 批。
2. **读 S-3**：另一台同构机器（信息传输系统）的说明书；干扰后自由复述。
3. **五类关系**，每类有「识别题 + 预测题」两个独立探针：
   时序 / 门控 / 反馈环 / 初始条件 / 方向。
4. **跨材料复测**：答错的关系，用第三台机器 E-5（生态循环）再测一次。
5. **压缩 / 反例 / 三级迁移 / 自述**。
6. **结果页**：五类关系每条一个状态（未发现 / 线索 / 暂定 / 跨材料复现）+ 证据；导出 JSON。

### 为什么用虚构材料

医学造影要打对比剂，否则看不见血管。测思维也一样：
**用你学过的知识测，看到的是「你记住了多少」；用你没学过的虚构系统测，看到的才是「你怎么组织」。**

虚构材料让真值可知（系统是我们造的），所以能客观判断「丢了什么」；同时排除了先验知识，不需要「平均人」常模。

### 四种丢失（不只一种「没答对」）

| 类型 | 含义 | 怎么发现 |
| --- | --- | --- |
| 未识别 | 提示了也没注意到这条关系 | 识别题错 |
| 未保留 | 提示时能答对，隔一会儿复述时没了 | 识别题对、复述没有、追问也说不出 |
| 表达缺失 | 知道，只是没说 | 复述没提，但追问能答对（不算丢失） |
| 认知变形 | 注意到了，但记成了别的 | 复述里有，但说反了 |

自由复述和反例三问**不自动评分**，原样保存、人工按 `docs/scoring-v0.3.md` 评。

## 输出长什么样

每条关系一条带证据的结论，例如：

```
关系 · 时序    状态：线索
  识别题：对；预测题：错；E-5 复测：对
  判读：转换失败（知道定义，换情境就用不出来）
  适用条件：虚构系统、文字呈现；反例：E-5 同关系对
```

导出的 JSON 里，每条关系带：`status`、`evidence_count`、`supporting_tasks`、`passed_tasks`、`uncertain_tasks`、`counter_evidence`、`conditions`、`loss_type`、`evidence`。

整份 JSON 还带一个 **`project` 字段**：项目说明（是什么/不是什么）、五类关系与状态的读法、字段说明、给讲解者的使用规则、以及一份可直接使用的提示词模板。**把整份 JSON 交给 AI 即可**，不需要再附别的说明。
另含：操作日志、每屏耗时、自由复述原文、识别/预测答案与信心、压缩、反例、迁移、自述。

**怎么用**：把 JSON 和 `docs/teaching-contract.md` 里的提示词一起交给 AI。

## 仓库结构

```
index.html                 测试本体（单文件，离线可跑）
docs/
  theory-v0.3.txt          方法与理论（纯文本，适合贴给 LLM 讨论）
  scoring-v0.3.md          主试话术、观察记录、复述/反例评分、进轮标准
  teaching-contract.md     怎么把结果变成 AI 的讲解提示词
  pilot-01.md              第一次试测发现了什么
  CHANGELOG.md             版本变化
LICENSE                    MIT
```

## 本地运行

直接双击 `index.html`（Chrome / Edge 桌面版最佳；手机未适配）。
不需要联网、不需要安装。

## 参与

欢迎提 issue，尤其是：

- 哪道题读不懂、有歧义（这是最有价值的反馈）；
- 在哪一步卡住 / 想跳过；
- 浏览器或系统上的显示问题；
- 你按 `docs/scoring-v0.3.md` 跑了 3~5 人，愿意分享匿名结果。

**不建议**把 `docs/theory-v0.3.txt` 里的答案键给准备做测试的人看——那会让测试作废。

## 许可

MIT（见 `LICENSE`）。内容与文档可自由使用、修改、转载；引用请注明来源。

## English

**Cognitive Contrast** is an experimental, unvalidated (~20 min) browser test that probes how a person processes an unfamiliar system and which relational information they reliably drop. It produces a tentative, evidence-tagged profile intended as **parameters for AI explanations**, not as a personality or ability label. Five relation types (order, gating, feedback loop, initial condition, direction), two independent probes each, plus a cross-material retest, compression, counterexample, and transfer tasks. Run `index.html` locally or via GitHub Pages. Read `docs/theory-v0.3.txt` for the full design (Chinese). MIT licensed.
