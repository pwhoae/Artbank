---
title: "AI帮你干活的时候，你的文件到底有没有泄露？"
source: "https://zhuanlan.zhihu.com/p/2091996559672079821"
author:
  - "[[AI偶然]]"
published:
created: 2026-11-30
description: "大家好，我是偶然，AI洞察，AI智能体，AI实战案例分享  每篇文章能给你带来一定的收获 今年通用办公 Agent 很火。 腾讯的 workbuddy ，字节的豆包工作，阿里的千文办公，百度的百度搭子.... 其中热度最高的当属腾…"
tags:
  - "clippings"
---
1 人赞同了该文章

### 大家好，我是偶然，AI洞察，AI智能体，AI实战案例分享

****每** 篇文章能给你带来一定的收获**

今年通用办公 Agent 很火。

腾讯的 workbuddy ，字节的 [豆包工作](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E8%B1%86%E5%8C%85%E5%B7%A5%E4%BD%9C&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLosYbljIXlt6XkvZwiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.42bz18bBs9_Z8HjI7su7ISIZyDltnVO4YzjUcKYt-0w&zhida_source=entity) ，阿里的千文办公，百度的百度搭子....

其中热度最高的当属腾讯的 workbuddy ，月活一度来到了 2000 万。

这里有一个我们最关心的问题：AI 帮我们干活的时候，文件数据到底有没有泄露的风险？

比如上篇文章是关于 AI 写标书的，那我们把资料上传给 AI 到底会不会存在泄露的可能性？

产品宣传中，每家产品都在讲 [数据安全](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E5%AE%89%E5%85%A8&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmlbDmja7lronlhagiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Z1haoYWL1zMOpzaDAbH4h6RDQ3nFHQeG0oaMQkUiNwQ&zhida_source=entity) ，数据不出镜，数据不出域，但讲的不是同一件事，那这也意味着不同的安全程度。

### 数据不出域，是指什么？

数据不出境这四个字，我们拆开看。

数据：这是个笼统的词。它至少装着四样东西：你输入的那句指令（prompt）、它读取的本地文件、它干活中间产出来的东西、最后交给你的成品。

这四样的数据完全不同，我们输入的指令里可能只有一句话的需求，本地的文件里可能就只是一份合同，但中间结果里可能带着客户信息。厂商讲的数据，其实只涵盖了其中一两样。

不出：它是个物理动作，它意味着什么？是数据不经过互联网传输？是数据不存储在服务器上？还是数据虽然在服务器上跑了一圈但没被留存？这三者的安全等级天差地别。

域：我认为这是最容易被偷换概念的地方。"域"可以指你的电脑，可以指你的企业内网，可以指某个 [云厂商](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BA%91%E5%8E%82%E5%95%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkupHljoLllYYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.VQ1HWIzmJJINKZ2hw_gn3073q8AzE_xyBvRiixXvPFQ&zhida_source=entity) 的专有云 VPC，可以指"国内机房"，甚至可以说是"国境线"。

当厂商说"数据不出域"的时候，"域"的边界画在哪里？

宣传上它们没说假话。每个字都是真的，只是没回我们开头的问题。

### 三家的数据处理方式

我翻了一下各家产品官方文档逐条对照，发现它们数据实际走的路并不一样！

### WorkBuddy：本地执行，但服务端处理片段

WorkBuddy 是腾讯出的 AI 工作台：你用大白话描述需求，它自己拆步骤、动手执行，最后直接交付能用的文档、表格、PPT，而不只是给你一段建议对话式 AI 。

![](https://pic4.zhimg.com/v2-55cf2c18b92fd7d70bc7b3f1e321c605_r.jpg)

WorkBuddy 的 [数据流向](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E6%B5%81%E5%90%91&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmlbDmja7mtYHlkJEiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.g5Du-pvBQD7eiq2-2p81KlU6L6tMgPotd2y_Q233Ph4&zhida_source=entity) 分三类。

默认模型：该情况下用户输入会经腾讯收集并转发至第三方大模型，为保障服务，会从本地设备收集对话记录。

自定义模型：该情况下，API Key 仅保存在本地设备，输入直接发给你所配的大模型，腾讯只做 [通信链路](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E9%80%9A%E4%BF%A1%E9%93%BE%E8%B7%AF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLpgJrkv6Hpk77ot68iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Af_IrXSDJCjdutT9tP8gDoV7G6-ouAk7n_yGOz_1VF4&zhida_source=entity) 转发，不读取、不存储输入/输出。

本地操作：打开文件、改系统设置等在本地完成，它们仅提供工具调用等 [技术辅助](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E6%8A%80%E6%9C%AF%E8%BE%85%E5%8A%A9&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmioDmnK_ovoXliqkiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.kqCG417QSZfiCtI0ZW5UpMF1fLRJpyf3L-SNHCRj-_8&zhida_source=entity) ，不会收集用户的信息。

![](https://pic3.zhimg.com/v2-79fad723318c05c05a727f48f2a06284_r.jpg)

Workbuddy 采用的是三层纵深防御 [安全架构](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E5%AE%89%E5%85%A8%E6%9E%B6%E6%9E%84&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLlronlhajmnrbmnoQiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.8ikqX7hwv--PfDeul-4-wBl5SNqR6T4DdvpOzCERgFY&zhida_source=entity) ，分别是技术防御层，管理管控层，合规审计层。

在技术防御层做得还是比较完整的，命令执行走 Bash 沙箱，文件系统只能访问预先授权的工作空间目录。

启动时仅拥有只读权限，编辑文件和运行命令需显式批准，权限分 allow（允许）、ask（询问）、deny（拒绝） 三档，同时还有防沙箱逃逸的配置保护。

我们在使用 workbuddy 时，体感能感受到的只有权限的批准，其它的我们并不知道。

既然感知不到，就只能看官方怎么说。官方的口径是：所有数据在用户本地环境执行处理，从根本上杜绝数据泄露风险。

但同一份官方文档里还有一句： [服务端](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=2&q=%E6%9C%8D%E5%8A%A1%E7%AB%AF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmnI3liqHnq68iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MiwiemRfdG9rZW4iOm51bGx9.Sx3mLf0zvspzqIfTDYsM8usbaSPWFNh6qy67UknU8fg&zhida_source=entity) 仅处理数据片段，用后即弃，不保存，不用于模型训练。

这两句放在一起，边界就清楚了。既然服务端要处理 [数据片段](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=2&q=%E6%95%B0%E6%8D%AE%E7%89%87%E6%AE%B5&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmlbDmja7niYfmrrUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MiwiemRfdG9rZW4iOm51bGx9.4LWl_W76m0YWiUEUmrUjOMg9C9fKAZIgH2WJ4J0KN0s&zhida_source=entity) ，数据就不完全在本地。它离开了用户的设备，只是没有被留存。

它的安全能力依托 [腾讯云 SaaS 体系](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E8%85%BE%E8%AE%AF%E4%BA%91+SaaS+%E4%BD%93%E7%B3%BB&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLohb7orq_kupEgU2FhUyDkvZPns7siLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.WhzJ9Jx63Nu0mBrNIuCQGCaHRDk5CSSpA_UnkT9MFXU&zhida_source=entity) ，安全策略云端下发，审计日志存于云上，物理边界由腾讯云把控，企业无法自主掌控。

总的来说：对个人用户，数据会离开你的设备，但平台承诺不留存、不训练。对企业用户，除了同样要接受这一点，还多了一层：边界和 [数据主权](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E6%95%B0%E6%8D%AE%E4%B8%BB%E6%9D%83&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmlbDmja7kuLvmnYMiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.A1xYO770MFOx4L6Ea1kro5htk7zyOf3R_i-p7KxPLfQ&zhida_source=entity) 都不在自己手上。

### 千问办公：三层隔离，隔的是阿里云内部的边界

千问办公是阿里整合 QoderWork、悟空、 [MuleRun](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=MuleRun&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiJNdWxlUnVuIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6Mjg1MDk3MDk1LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.-MDANqZoPOX9rClXkoUM4n6s33cgaZeu8LY-mzKG_kU&zhida_source=entity) 三款产品后的产物。

![](https://pic3.zhimg.com/v2-b5ad174251ae3b458d5f5235c8fdf5c2_r.jpg)

安全设计可以分三层来看。

第一层是 Agent 的 [行为边界](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E8%A1%8C%E4%B8%BA%E8%BE%B9%E7%95%8C&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLooYzkuLrovrnnlYwiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.LtjgnuK7_t2XAasWxqkFOcUmH-0EKkPyJrLsP96AgOQ&zhida_source=entity) ：

事前：把它限定在沙箱内执行，Agent 写代码、跑脚本、处理文件这些操作，默认全部在这个虚拟环境里面跑。 它在 [沙箱](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=4&q=%E6%B2%99%E7%AE%B1&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmspnnrrEiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6NCwiemRfdG9rZW4iOm51bGx9.hkQe5L0yof_B05ES091vD--rK7HwItoFlLSDnpvaIlA&zhida_source=entity) 里随便折腾，不会直接影响你电脑本机的真实文件、系统。哪怕代码写错、删文件，毁掉的只是沙箱里临时数据，你的本机不受影响。

事中：如果 AI 的任务需要操作你电脑真实文件，它的行为要跳出沙箱碰你本机时，这种越界的高风险动作，不会自动执行，会弹出请求，等你点同意才允许操作，你可以拒绝。

事后：有文件防删兜底，AI 删的文件不会直接永久消失，会做备份、放到类似回收站的机制，万一 AI 误删，你还能找回文件，防止数据丢失。

第二层是组织之间的数据边界：不同组织之间的用量、历史任务和内容资产互不打通，各自独立。

第三层是云基础设施上的隔离：租户隔离、 [权限隔离](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E6%9D%83%E9%99%90%E9%9A%94%E7%A6%BB&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmnYPpmZDpmpTnprsiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.xywPor_UyhwhSxMcpoKRr87cfyszI3Uv9pnYInoywqI&zhida_source=entity) 、传输隔离。

要注意，这三层都是阿里云上的逻辑隔离，数据在物理上仍然经过阿里云的网络通道和计算节点。

数据层面按组织隔离，不同组织之间的用量、任务历史和内容资产互不打通，每个组织拥有独立使用空间。

官方隐私文档的原话是，用户内容和相关数据存储在中国大陆境内的云服务环境中，除非获得用户或组织的明确授权，或依据法律法规要求，数据不会跨境传输。

平时用的桌面端 Agent 在本地执行文件操作，核心推理依赖阿里云的模型服务。所谓三层数据隔离，指的是 [阿里云基础设施](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E9%98%BF%E9%87%8C%E4%BA%91%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLpmL_ph4zkupHln7rnoYDorr7mlr0iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ee481DLFW3LHOXdGl7VXCvl5Ls1aydkafvG4bKbMnfw&zhida_source=entity) 上的逻辑隔离：租户隔离、权限隔离、传输隔离。数据在物理上仍然经过了阿里云的网络通道和计算节点。

（ [物理隔离](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E7%89%A9%E7%90%86%E9%9A%94%E7%A6%BB&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLniannkIbpmpTnprsiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Rinz5gmK8XEIAEVY0LNLckrO2aAzYzSm2EvBQzmXc7w&zhida_source=entity) ：硬件完全分开，两套独立设备，没有任何通路。 [逻辑隔离](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=3&q=%E9%80%BB%E8%BE%91%E9%9A%94%E7%A6%BB&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLpgLvovpHpmpTnprsiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MywiemRfdG9rZW4iOm51bGx9.JCmps5cY6GjfFmlcJpc7JrGNwiQGZZzKrWhV-jZQXSI&zhida_source=entity) ：硬件共用一套，靠软件、权限、网络策略隔开，物理底层线路是通的。）

![](https://pic2.zhimg.com/v2-9c2a381556be802f3b03d0aa2bd34243_r.jpg)

在官方宣传的六重 [安全认证](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E5%AE%89%E5%85%A8%E8%AE%A4%E8%AF%81&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLlronlhajorqTor4EiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.T-opkZ9orTOuiOwNh8LscrBgLzvV9qu-W_1WR0QaMWg&zhida_source=entity) 里对象是阿里云的基础设施，覆盖 [信息安全管理](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BF%A1%E6%81%AF%E5%AE%89%E5%85%A8%E7%AE%A1%E7%90%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkv6Hmga_lronlhajnrqHnkIYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.2JLz62UCAHDWPkMQkS5QkQyv-DAka99foseTubBVSQE&zhida_source=entity) 、公有云个人信息保护管理、个人信息管理、云安全管理、质量管理和 [信息技术服务管理](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BF%A1%E6%81%AF%E6%8A%80%E6%9C%AF%E6%9C%8D%E5%8A%A1%E7%AE%A1%E7%90%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkv6Hmga_mioDmnK_mnI3liqHnrqHnkIYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.pcbvEvN3AjrE1rZdWa6sSo6j9QOWmdeZPURbQQLpowc&zhida_source=entity) ，认证的是 [云平台](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BA%91%E5%B9%B3%E5%8F%B0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkupHlubPlj7AiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.n2nzjKcnzRGT-UW45I2plFGfTf4R1WExXEAFZGBu6Mk&zhida_source=entity) ，不是 Agent 产品本身。

对数据安全要求更高的用户，千问办公另有纯私有化部署方案，底层是自研芯片加 [千问模型](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E5%8D%83%E9%97%AE%E6%A8%A1%E5%9E%8B&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLljYPpl67mqKHlnosiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.sgqURZ_MY5oN99RZz8tZ9kvGVeYJIN-QgA1S1z7aZY0&zhida_source=entity) 全系列，数据不出企业自己的机房。这条官方在 [云栖大会](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BA%91%E6%A0%96%E5%A4%A7%E4%BC%9A&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkupHmoJblpKfkvJoiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.8d55mjs8cPqZmQng0B8z9yCzBWgDNrtZgFPfNAkvGbw&zhida_source=entity) 上讲过，但它属于可选方案，不是标准配置。

### 豆包工作：三家里唯一在文档里把上传写明的

豆包工作有一份专门的补充文档，叫豆包工作任务功能须知，隐私政策第 1.4.1 条明确指向它，用来解释本地电脑和 [云电脑](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BA%91%E7%94%B5%E8%84%91&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkupHnlLXohJEiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.llJnP1jNGRpxzcW6gj3-2-HaZO8FjsLssSxr5Csg0nM&zhida_source=entity) 两种模式下的信息处理机制。

![](https://pic4.zhimg.com/v2-99ec2b8939435a8b298bff043b1b8473_r.jpg)

关于本地文件，文档写得很直接：在本地电脑模式下，任务执行过程中仅在设备本地访问你的本地文件，仅执行任务所必需的本地文件，内容会被本地读取后上传至云端用于 [模型推理](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E6%A8%A1%E5%9E%8B%E6%8E%A8%E7%90%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLmqKHlnovmjqjnkIYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.C8nOClcJKz10leFjm4UTNtMLI5IjWmlrnj3A4NF2nfY&zhida_source=entity) 使用，不会持久化储存。

关于电脑屏幕，本地电脑操作过程中可能需要对设备屏幕进行截屏后进行屏幕内容理解，并据此调用文本指令操作本地电脑，或模拟点击、输入、拖动、截图等界面操作。屏幕截屏和 [结构化](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E7%BB%93%E6%9E%84%E5%8C%96&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLnu5PmnoTljJYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.lXU48fuC-fr4aDga_GdyKDu156j8-owwhWKyrvVNT6w&zhida_source=entity) 界面信息仅用于单次推理，推理完成后立即清除。文档同时写明，不会收集和存储用户输入的任何系统密码信息。

![](https://pic3.zhimg.com/v2-0f34406b8739d5bc1b5541c0f44534aa_r.jpg)

这几句把 Agent 的运行机制说全了：它必须看见屏幕，而模型不在本地，所以屏幕内容必须参与 [云端推理](https://zhida.zhihu.com/search?content_id=285097095&content_type=Article&match_order=1&q=%E4%BA%91%E7%AB%AF%E6%8E%A8%E7%90%86&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYxOTI5MzYsInEiOiLkupHnq6_mjqjnkIYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyODUwOTcwOTUsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.4oLCOnHpxGNUPDAsU9_XsnWotSVO_7smLRUce0bX1-s&zhida_source=entity) ，区别只在于有没有留下。

另外两处细节值得放在一起看。

权限方面，本地电脑模式首次使用时会在本地安装安全沙箱环境，授权分始终询问、按需确认、全部允许三档。

模式方面，切到云电脑后任务在云端的独立隔离环境中执行，云电脑不会默认访问本地设备中的文件和数据，但任务指令及完成任务所必需的信息会被传输至云端处理，本地电脑关机任务仍可继续。

隐私政策对存储位置的表述是，收集和产生的个人信息存储于中华人民共和国境内，目前不会传输至境外。

### 总结

总的来说，目前国内三家平时咱们用的比较多的 Agent 产品，数据都是会离开自己的设备，去到云端的。

至于是否安全，就看个人的情况与个人的理解来了。

不过对于普通人来说，大多数的数据也不太担心是否泄露。

发布于 2026-10-09 21:00・北京

赞同 1