# 城市井盖巡检与维修工单管理系统

**项目编号** `014`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 014，城市井盖巡检与维修工单管理系统」。具体材料以回复为准。

## 项目简介

系统用于市政单位管理井盖档案、责任区域、巡检路线、问题上报、维修派单、现场验收和备件领用。地图使用普通坐标点展示，不需智能传感器。

#### 适用角色

- **巡检员**　按路线检查井盖，登记状态、风险和现场图片。
- **调度员**　分类问题、设置级别、派发维修和跟踪逾期。
- **维修人员**　接单、安全围挡、更换或修复、领用备件和上传结果。
- **管理员**　维护区域、井盖类型、路线、队伍、备件和统计。

#### 核心功能

- **井盖台账**　编号、类型、道路、坐标、所属权单位、规格、安装日期、负责人和状态。
- **路线计划**　将井盖按道路组合为巡检路线，按周期批量生成任务。
- **巡检执行**　记录完好、松动、破损、丢失、沉降、异响等状态和必要照片。
- **快速上报**　允许巡检外的管理人员直接上报新问题，后端根据坐标和编号防重。
- **风险分级**　根据道路类型、破损程度和是否丢失分为一般、紧急、重大。
- **维修工单**　记录派发队伍、要求到场时间、安全措施、处理方案和备件。
- **备件领用**　管理井盖、井圈、警示物料的入库、领用、退回和当前库存。
- **验收关闭**　验收人员对处理结果、路面恢复和编号标识进行复查。

所有列表使用服务端分页，默认每页 10 条，可切换 20/50 条。切换筛选条件后页码回到第 1 页。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

系统综合道路等级、缺损类型、历史维修次数、周边人流和未处理时长计算风险分，形成红黄蓝三级巡检优先队列，并在地图中解释风险来源。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **维修派单台**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **验收档案页**　单独呈现“井盖风险分级巡检”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **问题**　待确认→待派单→处理中→待验收→已关闭，验收不合格转为返工中。
- 重大问题必须登记临时围挡措施，否则不允许提交维修结果。
- 备件领用数量不得大于可用库存，工单作废时必须退回未使用备件。

- **主流程**　发现问题→工单派发→现场维修→质量验收→恢复使用。

#### 系统设计

**技术要求**

井盖图片、隐患照片、维修前后对比图使用上传组件。使用普通地图坐标或系统内置示意图展示点位，不要求实时导航。

#### 可演示的业务场景

**统计与验收**

统计井盖类型、区域问题热力、问题趋势、平均响应时长、返工率、备件消耗和复发井盖。验收覆盖周期任务、重复上报、风险分级、紧急围挡、备件扣减/退回、返工和历史追溯。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/014/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 014」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
