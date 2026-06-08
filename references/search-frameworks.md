# 医学问题框架与检索词生成

## 选择框架

- PICOS：干预、治疗、预防、护理措施、诊断路径比较等问题。
- PECO：危险因素、暴露因素、环境因素、生活方式、药物暴露、预后因素等问题。
- PFO：疾病现状、流行病学、诊断标志物、预后、机制、广泛临床主题。
- 人群-研究因素-研究结局：适合中文医学综述和初步方向尚未严格方法学化的主题。

## PICOS 表

```markdown
| 要素 | 中文描述 | 英文关键词 | 主题词候选 | 同义词/缩写 | 纳入边界 | 排除边界 |
|---|---|---|---|---|---|---|
| P 人群 |  |  | MeSH/Emtree:  |  |  |  |
| I 干预 |  |  | MeSH/Emtree:  |  |  |  |
| C 对照 |  |  | MeSH/Emtree:  |  |  |  |
| O 结局 |  |  | MeSH/Emtree:  |  |  |  |
| S 研究设计 |  |  | Publication Type:  |  |  |  |
```

## PECO 表

```markdown
| 要素 | 中文描述 | 英文关键词 | 主题词候选 | 同义词/缩写 | 纳入边界 | 排除边界 |
|---|---|---|---|---|---|---|
| P 人群 |  |  |  |  |  |  |
| E 暴露 |  |  |  |  |  |  |
| C 对照 |  |  |  |  |  |  |
| O 结局 |  |  |  |  |  |  |
```

## PFO/人群-因素-结局表

```markdown
| 模块 | 中文概念 | 英文概念 | 主题词候选 | 自由词/缩写 | 备注 |
|---|---|---|---|---|---|
| 人群/疾病 |  |  |  |  |  |
| 研究因素 |  |  |  |  |  |
| 研究结局 |  |  |  |  |  |
| 研究场景 |  |  |  |  |  |
```

## 检索词生成规则

1. 先从用户中文方向提取核心概念，不要一开始堆叠过多限制。
2. 每个概念生成中文词、英文词、主题词候选、缩写、旧称、商品名或技术名。
3. 英文自由词优先使用 Title/Abstract 字段，主题词使用 MeSH/Emtree。
4. 中文数据库同时使用中文全称、简称、同义词和常见译名。
5. 对系统综述/Meta 分析，不要过早加入 outcome 限制，除非结果过多或主题必须由 outcome 定义。
6. 对叙述综述或范围综述，可生成宽检索式和窄检索式两版。

## 布尔逻辑模板

宽检索：

```text
(Population terms) AND (Exposure/Intervention/Factor terms)
```

结局限定检索：

```text
(Population terms) AND (Exposure/Intervention/Factor terms) AND (Outcome terms)
```

系统综述研究设计过滤：

```text
AND (randomized controlled trial[Publication Type] OR cohort[Title/Abstract] OR case-control[Title/Abstract] OR systematic review[Publication Type])
```

中文数据库模板：

```text
主题=(人群词 OR 疾病词) AND 主题=(干预词 OR 暴露词 OR 因素词) AND 主题=(结局词 OR 相关指标)
```

## 用户确认问题

在生成数据库表达式前，至少确认：

- 研究对象是否限定年龄、性别、疾病分期、地区或临床场景。
- 是否限定研究类型。
- 是否纳入中文文献。
- 是否限定发表年份。
- 是否需要系统综述/Meta 分析级别的严格纳排标准。
