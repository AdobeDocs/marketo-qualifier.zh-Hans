---
title: 配置轮廓设置
description: 了解如何在Adobe Marketo Qualifier配置文件设置中配置电子邮件连接、签名和日历可用性。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/YsrBduYA7jKhgxttexqMBBpgDIq23s6wUb4Wp6y6h3g'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8c781b4-253f-436e-b9f1-a71172814e41
    internal-label: Profile Settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '451'
ht-degree: 2%
---

# 轮廓设置

在左侧导航中，展开&#x200B;**[!UICONTROL 配置]**&#x200B;并选择&#x200B;**[!UICONTROL 配置文件设置]**。 使用这些设置管理您的个人详细信息、电子邮件连接、日历和聊天可用性。

![配置文件设置](assets/profile-email-config.png)

## 电子邮件设置

在&#x200B;**[!UICONTROL 电子邮件设置]**&#x200B;选项卡中，设置您的电子邮件连接。

* **[!UICONTROL 电子邮件连接]** — Select Microsoft Outlook或Google并遵循登录流程。 有关您审批的访问权限和管理员审批路径（如果需要），请参阅[连接Outlook](integrations.md#connect-outlook)。
* **[!UICONTROL 电子邮件签名]** — 添加或更新生成的电子邮件中使用的签名。

### 电子邮件起草上下文

![电子邮件上下文](assets/profile-email-instructions.png)

使用&#x200B;**[!UICONTROL 电子邮件起草上下文]**&#x200B;来设置电子邮件语调、结构和样式，以使电子邮件保持一致。

在&#x200B;**[!UICONTROL 电子邮件起草上下文]**&#x200B;区域以纯标记形式写入您的上下文。
使用它来定义：

* 音调和声音
* 结构和长度
* Personalization和问候语规则
* 主题行样式
* 如何使用参与信号
* 如何构建量度、证据和客户案例

默认情况下，草稿使用内部样式上下文，因此在添加自己的上下文之前，现有草稿不会更改。

## 日程表配置

连接日历会在[!DNL Adobe Marketo Qualifier]中设置您的个人预订页面和预订链接。 潜在客户会在其所在时区中看到您的开放时间。 Marketo Qualifier会将预订链接添加到您的外联电子邮件，因此您无需创建或粘贴计划URL。

在&#x200B;**[!UICONTROL 日历配置]**&#x200B;选项卡上，连接日历并配置会议首选项。

* **[!UICONTROL 日历连接]** — Select **[!UICONTROL 连接到Outlook]**&#x200B;或&#x200B;**[!UICONTROL 连接到Google]**&#x200B;并遵循登录过程。
* **[!UICONTROL 会议确认电子邮件]** — 定义目标客户在预订会议后收到的确认电子邮件的主题和正文。 要将Teams链接添加到会议，请选择&#x200B;**[!UICONTROL 包含Microsoft Teams会议链接]**。
* **[!UICONTROL 首选项]** — 设置默认会议长度和会议之间的缓冲区。

打开时间遵循您的[日历可用性](#calendar-availability)设置。 有关潜在客户预订体验以及预订的记录方式，请参阅[会议预订](outbound-workflows.md#meeting-booking)。

如果断开日历：

* 活动的预订链接停止工作。
* 预订页面显示临时不可用消息。
* 当您重新连接时，您的设置将被保留。

## 日历可用性

您在Adobe Marketo Qualifier中的日历可用性基于两个输入：

* 已连接的Outlook或Google日历
* **[!UICONTROL 日历可用性]**&#x200B;中的可用性和时隙规则

Marketo Qualifier会从连接的日历中读取忙/闲状态，而不是事件详细信息。 它将此状态与您的规则相结合，以确定潜在客户可以预订的时段。

您可以配置：

* 按星期几的工作时间
* 每天多个数据块，例如，上午9:00（正午）和下午1:00-5:00
* 您的时区
* 会议时长
* 会议前后缓冲
* 最低通知
* 预订窗口

>[!MORELIKETHIS]
>
>* [出站工作流](outbound-workflows.md)
>* [集成](integrations.md)
>* [任务](tasks.md)
