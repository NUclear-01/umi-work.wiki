# umi-work 项目文档（repowiki）

> 中文项目文档总目录。页面由仓库 `.qoder/repowiki` 同步导入；代码级权威文档仍在仓库 `docs/` 目录，两者以仓库源码为准。

## (顶层)

- [快速开始](快速开始)
- [架构总览与设计决策](架构总览与设计决策)
- [测试策略与用例总览](测试策略与用例总览)
- [部署与安全](部署与安全)

## API 参考

- [API 参考](API-参考/API-参考)
- [HTTP REST API](API-参考/HTTP-REST-API)
- [MCP 工具集（_mcp streamable-http）](API-参考/MCP-工具集（_mcp-streamable-http）)
- [SSE 事件流协议](API-参考/SSE-事件流协议)
- [外部 Agent 接入（HTTP 端点）](API-参考/外部-Agent-接入（HTTP-端点）)
- [框架内核门面 StepIO 与 console.py](API-参考/框架内核门面-StepIO-与-console.py)

## 任务层（tasks_）

- [任务 ABI 总则（docs_15-task-abi.md）](任务层（tasks_）/任务-ABI-总则（docs_15-task-abi.md）)
- [任务层（tasks_）](任务层（tasks_）/任务层（tasks_）)
- [新建任务脚手架与自检（devtools_new_task.py + devtools_verify_task.py）](任务层（tasks_）/新建任务脚手架与自检（devtools_new_task.py-+-devtools_verify_task.py）)
- [示例任务 demo_budget_split（表单、multi_guide、三种 checkpoint 与容错三件套）](任务层（tasks_）/示例任务-demo_budget_split（表单、multi_guide、三种-checkpoint-与容错三件套）)
- [示例任务 demo_hello_gate（三步：code→agent→code）](任务层（tasks_）/示例任务-demo_hello_gate（三步：code→agent→code）)
- [示例任务 demo_panel_review（type_ collab 与 variants 双口径）](任务层（tasks_）/示例任务-demo_panel_review（type_-collab-与-variants-双口径）)

## 前端层（static_）

- [FORMFIELD —— 表单输入项](前端层（static_）/JS-组件切片参考/FORMFIELD-——-表单输入项)
- [GUIDE —— 多页引导流程](前端层（static_）/JS-组件切片参考/GUIDE-——-多页引导流程)
- [HEARTBEAT —— 心跳检测行](前端层（static_）/JS-组件切片参考/HEARTBEAT-——-心跳检测行)
- [HISTORY —— 会话历史浏览](前端层（static_）/JS-组件切片参考/HISTORY-——-会话历史浏览)
- [INPUTHINT —— 输入框底部提示文案](前端层（static_）/JS-组件切片参考/INPUTHINT-——-输入框底部提示文案)
- [JS 组件切片参考](前端层（static_）/JS-组件切片参考/JS-组件切片参考)
- [QCARD —— 提问卡](前端层（static_）/JS-组件切片参考/QCARD-——-提问卡)
- [RAIL —— 右侧清单栏](前端层（static_）/JS-组件切片参考/RAIL-——-右侧清单栏)
- [SENDMSG —— 发送消息与附件](前端层（static_）/JS-组件切片参考/SENDMSG-——-发送消息与附件)
- [STREAM —— 流式 Markdown 与自愈](前端层（static_）/JS-组件切片参考/STREAM-——-流式-Markdown-与自愈)
- [TASKFLOW —— 思考块与回合隔离](前端层（static_）/JS-组件切片参考/TASKFLOW-——-思考块与回合隔离)
- [TRACEROW —— 工具调用追踪行](前端层（static_）/JS-组件切片参考/TRACEROW-——-工具调用追踪行)
- [组件总览与切片抽取机制](前端层（static_）/JS-组件切片参考/组件总览与切片抽取机制)
- [前端一致性验证](前端层（static_）/前端一致性验证)
- [前端层（static_）](前端层（static_）/前端层（static_）)
- [单页架构与渲染管线](前端层（static_）/单页架构与渲染管线)

## 应用层（根目录）

- [ZWCAD 联动与 MCP 服务器](应用层（根目录）/ZWCAD-联动与-MCP-服务器)
- [会话持久化与墓碑清理](应用层（根目录）/会话持久化与墓碑清理)
- [会话管理与 SSE 事件流](应用层（根目录）/会话管理与-SSE-事件流)
- [外部 Agent 接入层](应用层（根目录）/外部-Agent-接入层)
- [对话 Agent 链路](应用层（根目录）/对话-Agent-链路)
- [应用入口与路由总览](应用层（根目录）/应用入口与路由总览)
- [应用层（根目录）](应用层（根目录）/应用层（根目录）)
- [配置系统与令牌管理](应用层（根目录）/配置系统与令牌管理)
- [长期记忆（向量检索）](应用层（根目录）/长期记忆（向量检索）)

## 开发工具链与自动化

- [Handoff 文档生成](开发工具链与自动化/Handoff-文档生成)
- [任务脚手架与自检](开发工具链与自动化/任务脚手架与自检)
- [开发工具链与自动化](开发工具链与自动化/开发工具链与自动化)
- [桩清单与前端静态巡检](开发工具链与自动化/桩清单与前端静态巡检)

## 框架层（framework_）

- [Agent 步骤编排（kernel_agent.py）](框架层（framework_）/Agent-步骤编排（kernel_agent.py）)
- [flow.yaml 解析与 Schema 校验（kernel_flow_yaml.py + flow_schema.py）](框架层（framework_）/flow.yaml-解析与-Schema-校验（kernel_flow_yaml.py-+-flow_schema.py）)
- [Skills 装载与 Nouns 名词表（kernel_skills.py + skills_ + nouns_）](框架层（framework_）/Skills-装载与-Nouns-名词表（kernel_skills.py-+-skills_-+-nouns_）)
- [公开门面与导入约束（framework_api.py）](框架层（framework_）/公开门面与导入约束（framework_api.py）)
- [协作流程与收敛语义（kernel_collab.py）](框架层（framework_）/协作流程与收敛语义（kernel_collab.py）)
- [工作流引擎与 StepIO 门面（framework_kernel_engine.py）](框架层（framework_）/工作流引擎与-StepIO-门面（framework_kernel_engine.py）)
- [控制台面板与计时追踪（kernel_console.py + timing.py）](框架层（framework_）/控制台面板与计时追踪（kernel_console.py-+-timing.py）)
- [数据与 Artifact 抽象（kernel_data.py + refs.py + env.py）](框架层（framework_）/数据与-Artifact-抽象（kernel_data.py-+-refs.py-+-env.py）)
- [框架层（framework_）](框架层（framework_）/框架层（framework_）)
- [注册表机制（framework_registry.py）](框架层（framework_）/注册表机制（framework_registry.py）)
- [设置系统与 Python 槽位（settings.py + pyenv.py）](框架层（framework_）/设置系统与-Python-槽位（settings.py-+-pyenv.py）)
