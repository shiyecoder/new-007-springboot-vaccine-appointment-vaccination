# 基于SpringBoot+Vue的疫苗预约与接种追溯系统

**项目编号** `NEW-007`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-007，基于SpringBoot+Vue的疫苗预约与接种追溯系统」。具体材料以回复为准。

## 项目简介

提供疫苗信息公示、分时段预约、接种登记、电子接种证与不良反应上报，按疫苗剂次自动计算下一针时间并提醒，实现一人一档、全程可追溯。

社区接种门诊靠现场排队或电话预约，号源不透明，家长带着孩子跑空。接种记录分散在纸质接种证上，跨机构接种时查不到既往针次，不良反应也无处上报。

#### 适用角色

- **受种者/家长**　查询疫苗、预约时段、查看电子接种证、上报不良反应。
- **接种护士**　核验预约、登记接种、打印接种证、处理异常反应。
- **门诊管理员**　疫苗与号源维护、库存管理、接种统计。
- **疾控管理员**　跨机构查询接种记录、不良反应汇总。

#### 核心功能

**疫苗与号源**

- **疫苗维护**　品种、剂次、间隔、适用年龄。
- **放号规则**　按周设置开诊日与每日号源，支持临时加号。
- **库存登记**　按批号入库，接种时扣减。

**预约接种**

- **疫苗查询**　按年龄推荐应种疫苗，展示库存与门诊。
- **时段预约**　日历选日期，网格选时段，剩余号数可见。
- **资格校验**　校验年龄、既往针次与间隔，不符合直接拦截。
- **扫码核验**　到门诊出示预约码，护士扫码调出信息。

**接种登记**

- 护士操作，要求准确且可追溯。
- **健康问询**　逐项确认禁忌症，有异常需医生评估。
- **接种登记**　录入批号、部位、剂量，生成电子接种证。
- **下一针提醒**　按免疫程序自动算出下一针日期。
- **异常反应**　现场或居家上报，按严重程度分级处理。

**查询统计**

- **跨机构查询**　按身份证号查全部接种记录。
- **接种率统计**　按疫苗、年龄段、区域统计。
- **异常反应汇总**　按严重程度与疫苗品种统计。

#### 业务流程与规则

**核心业务流程**

门诊维护疫苗品种、剂次与每周放号规则。家长选择疫苗与时段预约，系统校验年龄与既往针次。到门诊扫码核验，护士核对健康问询后接种登记。系统生成电子接种证，自动计算并预约下一针。出现不良反应时家长在线上报，门诊跟进。疾控端按品种、区域汇总接种与异常数据。

**关键业务规则**

预约时校验剂次间隔，未到间隔时间不允许预约对应剂次。同一受种者同一疫苗同一剂次只能有一条有效接种记录。严重不良反应（3 级）必须 2 小时内上报疾控并电话随访。疫苗批号必填，用于后续追溯与召回。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **疫苗品种**　相关记录包括疫苗名称、生产企业、免疫规划、非免疫规划、总剂次、剂次间隔、适用年龄、可用、停用。
- **接种门诊**　相关记录包括门诊名称、地址、咨询电话、开诊日、每日号源。
- **预约号源**　相关记录包括门诊、指定疫苗、日期、开始、结束、放号数、已约数。
- **预约记录**　相关记录包括预约号、号源、受种者姓名、身份证号、监护人电话、疫苗、第几剂。
- **接种记录**　相关记录包括受种者、身份证号、疫苗、疫苗批号、剂次、接种日期、接种门诊。
- **不良反应**　相关记录包括关联接种记录、症状描述、轻微、中度、严重、发生时间、上报时间、待处理、已随访、已转诊、处理记录。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-007/10.jpg)

### 功能要点

- 疫苗与号源

- 预约接种

- 接种登记

- 查询统计

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-007」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
