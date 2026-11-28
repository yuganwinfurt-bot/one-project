# AI 全栈应用与智能体实践

五个通过真实 HTTP 接口协作的应用：优选商城、电商分析平台、客服工单系统、Agent 智能体和 RAG 知识库。商城与运营后台共用交易后端；客服处理咨询与售后；Agent 提供模型与工具执行；RAG 保存业务快照和可检索资料。

[打开在线项目作品集](https://www.yuganwinfurt.top/)

## 应用与源码

| 应用 | 已实现的主要能力 | 技术栈 | 独立仓库 |
|---|---|---|---|
| 优选商城 | PC/小程序、规格、购物车、订单、优惠券、拼团、售后、客服 | Vue 3、Vite、Element Plus | [customer-store](https://github.com/yuganwinfurt-bot/customer-store) |
| 电商分析平台 | 商品库存、订单履约、运营权限、自然语言查询、只读 SQL、操作审批 | FastAPI、SQLAlchemy、MySQL、Vue 3、LangGraph、MCP | [ecommerce-analysis-platform](https://github.com/yuganwinfurt-bot/ecommerce-analysis-platform) |
| 客服工单系统 | AI 接待、人工接管、消息队列、售后审核、通知、知识同步 | Next.js、React、TypeScript、FastAPI、SQLite | [ai-customer-service-agent](https://github.com/yuganwinfurt-bot/ai-customer-service-agent) |
| Agent 智能体 | 浏览器模型设置、工具循环、工作流、审批、会话、工作区、RAG | Python、FastAPI、原生 JavaScript、SQLite | [yugan-agent](https://github.com/yuganwinfurt-bot/yugan-agent) |
| RAG 知识库 | 多库/项目、上传解析、分片、向量、检索来源、增量同步 | Vue 3、FastAPI、LangChain、LangGraph、Chroma、Ollama | [rag-assistant](https://github.com/yuganwinfurt-bot/rag-assistant) |

作品集只承担展示与访问入口；本仓库是公开索引，不包含作品集源码。FrameFlow 与 BOSS 投递助手保留各自原仓库。

## 系统协作

```mermaid
flowchart LR
  Store[优选商城 PC / 小程序] --> Commerce[电商分析平台 API]
  Admin[电商运营后台] --> Commerce
  Commerce <--> Support[客服工单系统]
  Commerce -->|脱敏业务快照| RAG[RAG 知识库]
  Support -->|知识条目与匿名统计| RAG
  Agent[Agent 智能体] -->|限定知识库检索| RAG
  Commerce -->|受保护模型接口| Agent
  Support -->|受保护模型接口| Agent
  Commerce --> MySQL[(交易 MySQL)]
  Support --> SQLite[(客服 SQLite)]
  RAG --> Vectors[(SQLite / 文件 / Chroma)]
```

交易链路为：选择商品与规格 → 下单 → 模拟支付 → 后台履约 → 售后申请 → 客服工单 → AI 接待或人工处理 → 独立审批 → 商城消息与状态同步。支付和退款为演示流程，不产生真实扣款。结束聊天只结束会话，不替代售后审批。

Agent 的个人模型配置保存在当前浏览器；管理员可以向受保护中继发布当前模型，业务后端由中继调用。中继的选中状态驻留进程内存，重启后需要管理员重新打开控制台发布。RAG 检索返回资料与来源，模型据此组织回答；检索范围及私有库权限由服务端校验。

## 真实界面

以下为本地真实页面与隔离业务数据的验收截图。

![优选商城个人中心](assets/store-account.png)

![售后 AI 与人工客服联动](assets/store-support.png)

## 本地运行

五个仓库可放在同一父目录，保留原本地集合的目录名称：

```powershell
git clone https://github.com/yuganwinfurt-bot/customer-store.git customer-store
git clone https://github.com/yuganwinfurt-bot/ecommerce-analysis-platform.git customer-service-system
git clone https://github.com/yuganwinfurt-bot/ai-customer-service-agent.git ai-customer-service-agent
git clone https://github.com/yuganwinfurt-bot/yugan-agent.git yugan-agent
git clone https://github.com/yuganwinfurt-bot/rag-assistant.git rag-assistant
```

| 服务 | Windows 本地端口 | 依赖 |
|---|---:|---|
| Ollama | 11434 | 已安装的向量/聊天模型 |
| RAG API / 页面 | 8000 / 34173 | Ollama 向量模型，本地持久化目录 |
| Agent | 8020 | 个人浏览器模型；可选 RAG / Ollama |
| 电商 API / 后台 | 8001 / 35173 | 自备 MySQL、认证配置 |
| 客服 API / 页面 | 8002 / 3300 | 电商认证/业务桥接，Agent，可选 RAG |
| 优选商城 | 36173 | 电商 API；客服功能还依赖客服与 Agent |

Python 和 Node 版本、依赖及详细命令以各仓库 README、依赖文件和锁文件为准。先配置数据库和服务间令牌，再启动 API，最后启动页面。仓库不携带原始数据库、上传资料、账号密码或模型密钥。

本地原集合的启动器继续管理上述服务及私有作品集；独立仓库不依赖该启动器。原集合启动器共管理 10 个进程，单独停止商城不会停止共享电商后端。

Linux 上线的实际端口、域名前缀、Nginx 和进程管理须按服务器状态配置，不能把本地端口或 localhost 打进生产页面。各独立仓库支持其文档中的手动启动方式，不宣称原集合的 Docker Compose 可直接跨仓库复制运行。

## 工程验证与边界

- 买家与工作人员认证隔离；主动切换账号会取消旧请求；并发 401 统一处理并清理递归 next。
- 交易、库存、拼团及售后使用持久化数据与事务，写操作有权限和业务状态检查。
- 客服消息使用幂等标识、待送队列和失败状态；AI 回复不代表已退款。
- RAG 采用稳定知识库 ID、增量记录与分片关联；同步结果分别记录新增、更新、复用和失败。
- 本地验收使用隔离 MySQL、独立 SQLite/RAG 目录及独立端口，包含真实模型工具调用与浏览器交互。

本轮当前测试清单覆盖 392 项 Python 测试；另通过模型适配器与页面历史加载的 JavaScript 测试。真实模型只验证已配置的必要模型，不能据此宣称所有厂商均已实测。首次客服欢迎语有超时降级；当前只提供一个经明确授权的演示买家。任意资料需先授权，再发送给所选模型。
