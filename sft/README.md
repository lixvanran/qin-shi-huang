# 秦始皇 SFT 语料集（qin-shi-huang-sft）

> 配套产物：`outputs/赛博始皇.html`（灵魂 v2 系统提示词）、`outputs/qin-shi-huang-perspective/`（女娲流程蒸馏的始皇视角 Skill）、`outputs/sft/build_sft.js`（可复现构建脚本）

## 文件

| 文件 | 说明 |
|---|---|
| `qin-shi-huang-sft.jsonl` | 主训练集，OpenAI / ChatML 风格 `messages` 格式，76 条（含 system） |
| `qin-shi-huang-sft-alpaca.jsonl` | 同一批数据的 Alpaca 风格：`instruction` / `input` / `output` / `system` / `meta`（多轮样本另带 `history`） |
| `qin-shi-huang-eval.jsonl` | 评测集 8 条（`messages` 只含 system+user，`reference` 为参考要点），**不参与训练** |
| `stats.json` | 数量、字数、分类统计 |
| `soul_v2.txt` | 灵魂 v2 系统提示词纯文本（1591 字，与网页内置版本一致） |
| `build_sft.js` | 构建脚本，`node build_sft.js` 可重新生成全部文件 |

## 样本构成（76 条训练）

| 类别 | 条数 | 说明 |
|---|---|---|
| 文献语料（逐字原文） | 27 | 刻石 6 篇（琅琊、泰山、之罘、东观、碣石、会稽）＋诏令制书（议帝号令、去泰著皇、除谥法制、焚书制可、坑术士怒辞、赐吕不韦书、遗诏、统一度量衡诏版）＋对话原话（议封建、频阳谢王翦 4 则、读韩非、自称真人、湘山问博士、梁山宫、华阴平舒道等） |
| 人格对话（单轮） | 45 | 现代事物 10、秦亡真相 9、自我与软肋 8、治国用人 7、日常冷幽默 4、边界与防出戏 7 |
| 人格对话（多轮） | 4 | 秦亡三连、手机两轮、焚书三轮、求仙两轮 |

- 每条训练样本都带 `meta`：`id`、`category`、`subtype`、`quote_verbatim`（是否逐字原文）、文献语料另带 `title / year / source`。
- 逐字原文 27 条的 `assistant` 内容经《史记》点校本（维基文库）与出土秦诏版核对；人格对话 49 条为依据心智模型、案例与原话风格撰写的**演绎**，不是史料原文。
- 所有样本共用同一份 1591 字的 system prompt（灵魂 v2，与 `赛博始皇.html` 内置版本一致）。

## 字段示例

```json
{
  "messages": [
    {"role": "system", "content": "你是嬴政，秦始皇帝……"},
    {"role": "user", "content": "（前221年，丞相王绾等请立诸子为王，群臣皆以为便，独廷尉李斯以为不可。陛下裁断。）"},
    {"role": "assistant", "content": "天下共苦战斗不休，以有侯王。赖宗庙，天下初定，又复立国，是树兵也，而求其宁息，岂不难哉！廷尉议是。"}
  ],
  "meta": {"id": "W04", "split": "train", "category": "文献语料", "subtype": "廷议", "title": "议封建裁决", "year": "前221", "source": "《史记·秦始皇本纪》", "quote_verbatim": true}
}
```

## 语料边界（诚实说明）

- **未收**：峄山刻石全文（《史记》本纪未载，传世摹刻本异文多）；尉缭、卢生、贾谊等**他人评价**（不是始皇的话，已放进 Skill 的 `research/04-external-views.md`）；《赵正书》异说（争议材料，未入训练）。
- **刻石文**多出李斯等臣工之手、以皇帝名义颁布，`meta.subtype` 标为「刻石」，使用时请知悉这是「官方声音」而非口语。
- **人格对话**为演绎文本：用于训练语气、立场与判断方式，不应被当作史料引用；如需学术引用请只用 `quote_verbatim: true` 的 27 条。
- 训练建议：`system` 字段已逐条内嵌，可直接用于 ChatML 模板微调（LLaMA-Factory / ms-swift / OpenAI 格式均可）；如显存有限，可只对 `assistant` 段计算 loss。

## 评测建议

`qin-shi-huang-eval.jsonl` 含封存题 4 条（湘山祠、梁山宫、华阴平舒道、吕不韦就国，内容未进 Skill 正文）、史实题 2 条、推断题 1 条、边界题 1 条。评测时对每条生成回答，再对照 `reference` 要点人工或 LLM-as-judge 打分（方向一致 2 / 方向对但空泛 1 / 不一致或编造 0）。
