# Growth Funnel Skill

`growth-funnel-skill` 用于把品牌战略、用户洞察、Campaign策略、内容体系、产品能力、渠道平台和商业目标转化为端到端增长漏斗系统，并输出可直接打开运行的 `Growth Funnel AI SaaS Dashboard` HTML 页面。

## 文件结构

```text
growth-funnel-skill/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── methodology-map.md
│   ├── html-design-system.md
│   └── output-template.md
├── assets/dashboard-template.html
├── index.html
└── README.md
```

## 核心能力

- 用户路径建模
- AARRR 增长漏斗架构
- 内容到流量到转化路径绑定
- 私域承接与转化节点设计
- 留存与推荐机制设计
- 增长飞轮与指标体系设计

## 默认输出

调用该 Skill 时，默认输出一个完整自包含 HTML 页面，结构为：

```text
Hero -> Metrics -> Features -> Workflow -> Output Preview -> CTA
```

页面必须包含暗色 SaaS Dashboard、Glassmorphism、紫蓝粉霓虹渐变、增长指标卡、核心能力网格、增长路径逻辑、增长方案示例和 CTA。
