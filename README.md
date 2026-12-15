# 基于SpringBoot+Vue的个人健康信息管理系统的设计与实现

**项目编号** `A-053`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-053，基于SpringBoot+Vue的个人健康信息管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

本系统旨在解决个人健康数据来源多样、形式分散、传统手工记录效率低下等问题，通过构建一个基于JavaEE平台的个人健康信息管理系统，实现对个人各类健康信息的集中化、数字化、系统化管理。系统支持健康数据的录入、存储、查询、统计分析与可视化展示，辅助用户进行科学的自我健康管理。

为管理员提供统计、用户、角色、Diet、报表、菜单等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **普通用户**　注册登录后可管理个人健康信息，查看统计报告。
- **管理员**　系统管理、用户管理、数据维护等后台管理功能。

#### 核心功能

**模块一：用户管理与权限控制**

- **用户注册**　新用户注册账号，填写基本信息。
- **个人信息维护**　用户查看、修改个人基本资料（姓名、性别、年龄、联系方式等）。
- **角色权限控制**　基于角色的访问控制（RBAC），区分普通用户与管理员权限。
- **密码管理**　修改密码、密码加密存储。

**模块二：健康数据记录与管理（核心模块）**

- **基本体征记录**　录入身高、体重、血压、血糖、心率等基本健康指标。
- **体检报告管理**　上传、存储、查看体检报告信息。
- **用药记录**　记录用药名称、剂量、频次、时间等信息。
- **运动记录**　记录运动类型、时长、消耗热量等。
- **饮食记录**　记录每日饮食内容、摄入热量等。
- **病历记录**　记录就诊信息、诊断结果、医嘱等。
- **数据分类管理**　按类别（体征/运动/饮食/用药/病历）分类管理健康数据。
- **CRUD操作**　对所有健康数据支持增加、删除、修改、查询操作。
- **多种录入方式**　支持手动录入等灵活的数据录入方式。

**模块三：数据统计分析与可视化**

- **多维度统计**　按时间、类别等维度对健康数据进行统计分析。
- **趋势分析**　分析体重、血压、血糖等指标的动态变化趋势。
- **折线图展示**　以折线图直观展示健康指标随时间的变化。
- **柱状图展示**　以柱状图对比不同时段的健康数据。
- **健康指标变化追踪**　长期跟踪各项健康指标变化情况。

**模块四：健康报告生成**

- **自动生成报告**　基于一段时间的健康数据，自动生成健康趋势报告。
- **阶段性健康总结**　提供周/月/年等阶段性的健康状况总结。
- **个性化健康建议**　结合数据分析结果，提供针对性的健康观察建议。

**总结**

健康数据记录与管理 — 体征、体检、用药、运动、饮食、病历等多维度健康数据的CRUD。数据统计分析与可视化 — 多维度统计、趋势分析、图表展示。健康报告生成 — 自动生成趋势报告、提供健康建议与风险识别。系统管理 — 管理员后台管理功能。系统在安全性（Spring Security认证授权、数据加密）、可扩展性（模块化架构）和用户体验（响应式设计、简洁界面）方面均有明确要求，为后续开发提供了清晰的需求指导。

#### 系统设计

**技术架构**

- **表现层**　Vue.js 前端页面，负责用户交互与数据展示。
- **业务逻辑层**　Spring Boot 后端服务，处理业务逻辑。
- **数据访问层**　MyBatis/MyBatis-Plus，封装数据库操作。

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/01.jpg)
[![演示视频 00:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/02.jpg)

[![演示视频 00:16](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/03.jpg)
[![演示视频 01:23](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/04.jpg)

[![演示视频 01:44](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-053/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-053」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
