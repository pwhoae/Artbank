---
title: "WorkBuddy 如何保障数据安全？-腾讯云开发者社区"
source: "https://cloud.tencent.com/developer/techpedia/2610/20526"
author:
published:
created: 2026-12-01
description: "WorkBuddy 的企业合规性由本地执行、权限隔离、审计留痕三重机制硬性保障，从架构设计层面确保数据安全，而非仅靠宣传话术。1. 所有文件处理都在本地完成，不上传原始数据这是合规底线。WorkBuddy 使用本地化 AI 执行引擎，E"
tags:
  - "clippings"
---
\> >WorkBuddy 如何保障数据安全？

## WorkBuddy 如何保障数据安全？

词条归属：WorkBuddy

WorkBuddy 的企业合规性由 **本地执行、权限隔离、审计留痕** 三重机制硬性保障，从架构设计层面确保 [数据安全](https://cloud.tencent.com/developer/techpedia/1724) ，而非仅靠宣传话术。

#### 1\. 所有文件处理都在本地完成，不上传原始数据

这是合规底线。WorkBuddy 使用本地化 AI 执行引擎，Excel、PDF、合同文本等文件从不离开用户电脑。即使需要调用云端大模型进行推理，也仅传输必要的指令和最小化上下文，原始文件内容全程保留在本地。

#### 2\. 细粒度权限控制 + 文件级访问白名单

WorkBuddy 不依赖操作系统级权限，而是通过 **iOA** [**零信任**](https://cloud.tencent.com/developer/techpedia/1566) **网关** 和 **PC 管家沙箱** 双层拦截：

- 用户必须先完成 SSO [单点登录](https://cloud.tencent.com/developer/techpedia/1597) + 设备指纹绑定，才能启用任意 Skill；
- 每个任务启动前，WorkBuddy 会弹出执行计划预览，明确列出将读取哪些文件夹（如仅限 D:\\Projects\\Q3\_Report），用户手动确认后才执行；
- 自动拦截高危路径访问，例如 C:\\ [Windows](https://cloud.tencent.com/developer/techpedia/1822) \\System32、%APPDATA% 等系统或敏感目录。

#### 3\. 操作全程可追溯，满足等保 2.0 三级审计要求

每次执行都会生成唯一 **TraceID** ，绑定真实员工账号，并记录：

- 发起时间与源 IP（非代理 IP，是终端真实出口）；
- 调用的 Skill 名称（如"合同关键词合规审查"）；
- 输入参数摘要（不含原始合同内容，只记"上传了 1 份 PDF，启用 GDPR 检查"）；
- 返回状态码（如 200 表示完成，403 表示因权限不足被阻断）。

这些日志直通企业统一审计后台，和 [CodeBuddy](https://cloud.tencent.com/developer/techpedia/2312) 共享同一套合规看板——不是"能查"，而是"默认全记、不可删、不可绕"。

#### 4\. 国内首批通过信通院 Claw 可信能力评估

WorkBuddy 在以下层面建立了完整的合规保障体系：

- **供应链管理可信** ：针对 Skills、 [MCP](https://cloud.tencent.com/developer/techpedia/2621) 工具及外部模型建立了完整的接入审查与运行监控机制，有效识别和管控供应链引入的安全风险；
- **权限管理可信** ：支持主体身份认证、最小权限原则、动态权限管理与高危操作拦截；
- **运行管理可信** ：具备感知可信过滤、提示词攻击防护、高敏感操作审批及推理过程可视化等能力，保障 [智能体](https://cloud.tencent.com/developer/techpedia/2547) 行为透明可控；
- [**数据管理**](https://cloud.tencent.com/developer/techpedia/1723) **可信** ：针对 [数据存储](https://cloud.tencent.com/developer/techpedia/1720) 、传输与销毁各环节实施加密保护，记忆系统具备内容防护、访问管控与用户隔离能力，并通过多渠道 DLP 检测与溯源机制防范 [敏感数据](https://cloud.tencent.com/developer/techpedia/2339) 外泄。

#### 5\. 全链路安全防御"组合拳"

腾讯为 WorkBuddy 推出了一套全链路安全防御体系：

- **向内隔离** ：通过云端 Lighthouse、企业 iOA 及个人电脑管家沙箱，为 WorkBuddy 建立严苛的物理与系统级隔离墙；
- **向外防御** ：创新推出安全 AI Skills（如 [漏洞扫描](https://cloud.tencent.com/developer/techpedia/1773) 、本地 [数据脱敏](https://cloud.tencent.com/developer/techpedia/1202) 插件），让 AI 自己学会抵御黑客与流量攻击。

词条知识树 *10个知识点*

[更多](https://cloud.tencent.com/developer/techpedia/2610)

- [WorkBuddy 的主要功能有哪些？](https://cloud.tencent.com/developer/techpedia/2610/20521)
- [WorkBuddy 如何帮助用户提高工作效率？](https://cloud.tencent.com/developer/techpedia/2610/20522)
- [WorkBuddy 是免费的吗？](https://cloud.tencent.com/developer/techpedia/2610/20523)
- [WorkBuddy 支持哪些 AI 模型？](https://cloud.tencent.com/developer/techpedia/2610/20524)
- [WorkBuddy 的 Skills 技能包是什么？](https://cloud.tencent.com/developer/techpedia/2610/20525)
- [WorkBuddy 如何保障数据安全？](https://cloud.tencent.com/developer/techpedia/2610/20526)
- [WorkBuddy 支持远程控制电脑吗？](https://cloud.tencent.com/developer/techpedia/2610/20527)
- [WorkBuddy 能同时处理多个任务吗？](https://cloud.tencent.com/developer/techpedia/2610/20528)
- [WorkBuddy 如何创建自动化任务？](https://cloud.tencent.com/developer/techpedia/2610/20529)
- [WorkBuddy 支持自定义技能扩展吗？](https://cloud.tencent.com/developer/techpedia/2610/20530)

交个朋友

加入腾讯云官网粉丝站

蹲全网底价单品 享第一手活动信息

![](https://cs.cloud.tencent.com/group1/M00/2E/70/C6E9n2gN0X-ACMf9AAAeCb2HQQE475.png?id=1)

相关产品与服务

大模型服务平台 TokenHub

[腾讯云大模型Token Plan个人版28元/月起](https://cloud.tencent.com/act/pro/tokenplan?from=21340&from_column=21340)