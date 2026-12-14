# 你好，我是张惠湘

山东大学 · 计算机科学与技术 · 本科 · 2028 届

关注 **Java 全栈开发与 AI 应用工程**。以 Java 后端为主，结合 Vue 前端、Python Agent 和异步任务系统，完成从业务处理、界面交互到 Linux 部署与验证的完整交付。

## 项目

### AI 隐患识别与工单管理平台

面向安全管理场景，将摄像头 AI 识别结果转为可审核、可追溯的工单和隐患记录，提供运营后台、权限管理、证据查看和可视化大屏。

- **核心链路**：MQTT 上报 → 原始消息落库 → 后台领取与批次匹配 → 识别事件 → 审核工单 → 隐患台账。
- **工程设计**：有界线程池、任务租约与重试、多层幂等、事务与唯一约束、文件存储适配及失败补偿、项目数据权限。
- **全栈交付**：Vue 3 / TypeScript、ECharts、高德地图下钻；Docker、Nginx 与 HTTPS 部署。
- **技术栈**：Java 17、Spring Boot、MyBatis-Plus、MySQL、Redis、MQTT、MinIO / COS、Vue 3。

[项目介绍、截图与流程图](https://github.com/ZhangHuixiang1104/AI-Hazard-Platform-Showcase) · [在线演示](https://82.157.170.233/login)

> 校企合作项目，应用源码保持私有；公开仓库仅展示项目说明、界面和技术设计，不包含客户数据、内部配置及凭据。演示采用独立示例环境。

### Cammate 多模态摄影助手

将照片咨询、摄影知识检索、参考方案和确认后出图串成一条可追踪的创作流程。Android 提供相机与社区入口，网页提供 Agent、拍摄参考和创作记录。

- **Agent 链路**：文字 / 图片输入 → 持久化运行 → Worker 领取 → Agent Loop → 工具调用与知识检索 → 方案确认 → 异步创作任务。
- **模型与工具**：自实现 Agent Loop、工具注册和参数校验、多轮上下文、MCP 工具调用、向量 RAG、SSE 进度事件。
- **工程设计**：FastAPI / Pydantic、asyncio、SQLite 持久化、Redis ZSet 队列、租约心跳、任务取消和异常恢复。
- **部署验证**：Docker Compose 分离 API、Worker 与 Redis，支持 Linux 部署、前后端访问控制及浏览器流程验证。

[公开源码与代码导航](https://github.com/ZhangHuixiang1104/Cammate) · [摄影助手网页版](https://49.232.157.127/agent/login) · [拍摄参考](https://49.232.157.127/references/ui) · [安卓测试版](https://49.232.157.127/downloads/Cammate-latest.apk)

> 网页与安卓功能范围不同，实时相机、完整社区等请使用 Android App。在线演示账号可单独提供，密码不保存在公开仓库。

## 技术方向

| 方向 | 项目中使用的技术与实践 |
| --- | --- |
| Java 后端 | Spring Boot / MVC、依赖注入、声明式事务、线程池、定时任务、异常处理 |
| 数据与一致性 | MySQL、SQL、索引、事务隔离、锁、唯一约束、条件更新；Redis 缓存与任务队列 |
| AI 应用 | FastAPI、Pydantic、asyncio、Function Calling、Agent Loop、RAG、MCP、SSE |
| 前端 | Vue 3、TypeScript、Axios、Pinia、Vue Router、ECharts、地图分层下钻 |
| 工程交付 | Git、Docker Compose、Linux、Nginx、HTTPS、单元测试、接口与浏览器流程验证 |

希望在实习中继续参与业务系统与 AI 应用开发，重视代码可读性、问题定位和工程落地。
