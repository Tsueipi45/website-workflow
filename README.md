# website-workflow

一个给 Codex 用的建站技能。描述你想做的网站，它会按阶段调用五个已有技能，先做出能验证核心任务的页面，再扩展全站、检查交互并交付。

例如，制作摄影师的作品集时，先让访客能在手机上浏览一组作品、查看服务信息并找到预约入口。确认这条路径顺畅后，再用同一套设计完成其他相册和页面。

## 五个技能如何分工

| 技能与上游仓库 | 什么时候调用 | 负责什么 |
| --- | --- | --- |
| [`impeccable`](https://github.com/pbakaus/impeccable) | 开工、样板评审、交付前 | 用 `init` 和 `shape` 梳理用户、目标与任务路径。用 `critique` 评审样板，按需用 `adapt`、`harden`、`polish` 改善小屏布局、异常状态和视觉细节，最后用 `audit` 检查实际页面。 |
| [`ui-ux-pro-max`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 选择设计方向时 | 根据行业、受众和使用场景检索布局、配色、字体与交互建议，形成全站规范。已有设计系统时只补充缺失的细节。 |
| [`frontend-design`](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | 样板设计与前端实现时 | 把真实内容和设计规范转成页面，确定首屏重点、信息层级、排版和品牌特色，给出桌面与手机预览。 |
| [`vercel-react-best-practices`](https://github.com/vercel-labs/agent-skills/tree/main/skills/react-best-practices) | 仅 React 或 Next.js，从第一个组件开始 | 检查数据请求是否可以并行、首屏是否加载了多余代码、组件是否重复渲染。静态 HTML、Vue 等项目跳过此项。 |
| [`web-design-guidelines`](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | 界面代码完成后 | 依据随附的 Web 界面规范审查代码，检查表单、焦点、键盘、触控和可访问性等问题，标出文件与行号，便于修复。 |

## 安装

本仓库只包含工作流。五个上游技能需分别安装，各自的许可和运行要求见上表链接。已有的技能可直接复用。

把下面这段发给 Codex，使用内置的 `skill-installer` 安装到个人技能目录。

```text
请用 $skill-installer 按下面的 GitHub 仓库和仓库内路径安装技能。
先检查已安装的技能，跳过同名项，不覆盖本地修改。

Tsueipi45/website-workflow          路径 .，指定名称 website-workflow
pbakaus/impeccable                   路径 .agents/skills/impeccable
nextlevelbuilder/ui-ux-pro-max-skill  路径 .claude/skills/ui-ux-pro-max
anthropics/skills                    路径 skills/frontend-design
vercel-labs/agent-skills             路径 skills/react-best-practices 和 skills/web-design-guidelines

安装后检查各技能的 SKILL.md，并验证 Impeccable 引擎与 UI/UX Pro Max 搜索脚本可以运行。
```

如果五个依赖都已安装，也可以只克隆本仓库。以下命令适用于使用默认 Codex 目录的 PowerShell 环境。

```powershell
git clone https://github.com/Tsueipi45/website-workflow.git "$HOME/.codex/skills/website-workflow"
```

使用自定义 `CODEX_HOME` 时，将目标改为该目录下的 `skills/website-workflow`。UI/UX Pro Max 的搜索脚本需要 Python 3。Impeccable 首次启动可能需要联网下载引擎。React 技能目录名为 `react-best-practices`，注册名为 `vercel-react-best-practices`。

## 在 Codex 中使用

安装后打开新对话。可以直接描述建站需求，也可以点名 `$website-workflow` 确保选用这套流程。以下是对话提示词。

**新建网站，先确认样板**

```text
$website-workflow 为独立摄影师做一个作品集网站。
访客主要用手机浏览照片，最终希望他们预约拍摄。
先做首页和一个相册的可点击样板，给我看手机和电脑效果。
```

**改版已有网站，自主完成**

```text
$website-workflow 改版现有 Next.js 官网，保留品牌色、路由和表单接口。
请自主完成全站，测试询价成功和失败重试两条路径，交付预览，暂不发布。
```

## 从需求到交付

1. **明确范围**　检查现有代码和资料，确定访客、主要动作、成功条件及所需数据。
2. **确定设计规范**　沿用已有品牌约束，为缺失的颜色、字体、布局和交互规则选择方案。
3. **验证样板**　预览核心页面和操作路径。默认确认样板后再扩展，已有获批方案或明确授权自主完成时可直接继续。
4. **完成全站**　复用组件、接入接口，标明模拟数据和未接通的功能。
5. **打磨体验**　处理长文本、窄屏、加载、空状态、失败反馈与重试。
6. **审查与复测**　结合代码审查和浏览器实测，运行项目已有的测试与构建，修复后重新验证关键路径。
7. **交付**　提供预览、代码位置、测试结果及未验证项。只有明确授权并指定目标环境后才部署。

## 调用边界

- [`SKILL.md`](SKILL.md) 定义阶段和分工。[`agents/openai.yaml`](agents/openai.yaml) 允许 Codex 根据需求自动选择此技能，具体匹配取决于请求内容。
- 只改一个按钮、单独做代码审查或处理纯后端任务时，通常无需执行完整流程。只要求规划时不会改代码。
- 如果缺少依赖或无法运行某项检查，工作流会说明影响，继续完成可执行的部分，并在交付时标出未验证项。
