# vision-first

> 开场锚定 + 锁后只读 + 节点跳出 —— 让愿景做指南针，而不是会议纪要。

一个 Claude Code skill。在新会话开场时，强制走"画面感五项校验"仪式把 vision 落盘；落盘之后任何 Edit/压缩/重组都禁止；关键岔路（commit / 部署 / 架构锁定 / 阶段切换）主动跳出来对照愿景。

## 核心信念

愿景是**指南针**，不是执行手册。

- 指南针的价值来自"它一直指向那个北"——不是越精确越好，而是**不被涂改**。
- 一旦以"同步用户最新理解"为由去 Edit 它，它就不再是指南针，它变成了会议纪要。
- 全部纪律可以归到一句话：**锚定一次 → 永久只读 → 引用原文 → 关键岔路主动对照**。
- "永久只读"针对**写**，"引用原文"针对**读**——写不许涂改，读不许压缩。

## 三种模式

| 模式 | 触发 | 动作 |
|---|---|---|
| **A 开场锚定** | 没有 vision 文件 + 用户在请求实际工作 | 走 Q1+Q2 仪式 → 落盘双栏 → 一句话复述确认 |
| **B 锁后只读 + 节点跳出** | vision 已存在 | 默认沉默对照；关键岔路出声 Q3；引用时**原文整稿**贴出 |
| **C 元讨论跳过** | 在聊 skill / hook / settings 本身 | 直接进入用户请求 |

不确定属于哪类时：**优先 C**（少烦胜过乱烦）。

## 何时调用

- 进入一个项目目录、用户请求做实际工作（不是闲聊不是改配置）但还没有 vision 文件
- 任何会动 vision 文件的 Edit/Write 调用 —— skill 来拦截
- 要把 vision 复述/总结/压缩给用户时 —— skill 强制改成原文整稿
- 高风险节点（commit / 部署 / 依赖换 / 架构锁 / 阶段切换）需要主动对照愿景

即使用户没提"vision"二字，只要工作目录像真实项目（有代码 / .git / plans）且 vision 文件缺失，这个 skill 就该触发。

## 安装

```bash
# 全局可用
git clone https://github.com/jjjaaammmeeesss/vision-first.git ~/.claude/skills/vision-first

# 或只在某个项目里用
git clone https://github.com/jjjaaammmeeesss/vision-first.git <project>/.claude/skills/vision-first
```

## 仓库内容

- `SKILL.md` —— 三种模式的完整工作流、画面感五项校验、Q1/Q2/Q3 模板
- `template.md` —— vision 文件双栏落盘模板

## License

[Apache-2.0](LICENSE)
