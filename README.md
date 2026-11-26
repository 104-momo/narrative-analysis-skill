# narrative-analysis-skill

用经典叙事学范畴分析叙事作品（小说、影视剧、叙事诗）的技能包：先判定叙事并切分故事/话语，再按声音、聚焦、时间、人物、可靠性等维度逐项取证，最后结合语境给出结构判断与意识形态分析。

## 内容

- `SKILL.md`：技能入口，含适用边界、核心原则与能力路由表
- `references/capabilities/`：14 张能力卡
  - `nar-narrative-test` 叙事判定与故事/话语切分
  - `nar-plot-skeleton` 情节骨架提取
  - `nar-communication-layers` 叙述交流分层与隐含作者
  - `nar-narrator-intervention` 叙述者类型与干预
  - `nar-focalization` 聚焦判定与聚焦变化
  - `nar-narrative-time` 叙述时间（时序/时长/频率）
  - `nar-actant-character` 行动元与人物描绘
  - `nar-reliability` 叙述者可靠性（三轴 + 可逆性）
  - `nar-telling-showing` 讲述/展示
  - `nar-ideology-pov` 视点—意识形态
  - `nar-multi-narrator-structure` 多叙述者配置
  - `nar-autofiction` 自我虚构
  - `nar-postmodern-features` 后现代叙事特征
  - `nar-lyric-narratology` 抒情文本叙事学
- `references/overview.md`、`glossary.md`、`cheatsheet.md`、`capability-index.md`：概览、术语、速查与完整意图索引
- `BUILD_MANIFEST.json`：构建清单

## 使用

把整个目录放到宿主技能目录下，例如：

```bash
cp -R narrative-analysis-skill ~/.trae-cn/skills/narrative-analysis
```

之后按 `SKILL.md` 的路由表加载对应能力卡。

## 来源与说明

蒸馏自谭君强《叙事学导论：从经典叙事学到后经典叙事学》（第 2 版），每张卡片保留原文出处与书页定位。

卡片中的“影视转译提示”是跨媒介类推，并非原书结论，使用时需按具体作品校准。
