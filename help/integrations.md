---
title: 管理集成
description: 了解如何在Adobe Marketo Qualifier中连接Outlook、管理CRM连接、映射入站字段、同步活动和配置全局电子邮件选择退出。
feature: Agentic AI, Sales Insights, Account Journeys
role: User, Admin
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da701e37-3227-4187-b68a-914277252a79
    internal-label: Integrations
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
subfeature_v2:
  - id: d2fe5f36-5653-5902-937c-9d3026104284
    internal-label: CRM integrations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: f8c7c9fa4c2f55360bf4521a3dc6b901af985ac0
workflow-type: tm+mt
source-wordcount: '1770'
ht-degree: 0%
---

# 集成

连接Outlook以发送电子邮件，识别潜在客户回复，并安排会议。 要使Account Qualification Agent (AQA)和出站工作流能够使用潜在客户、联系人、客户、商机、活动和所有者，您还可以将Adobe Marketo Qualifier连接到Salesforce或Microsoft Dynamics 365。 Marketo Qualifier读取CRM数据，可以将外联活动和选择退出状态写入回CRM，并可以将外联活动同步到Marketo。 它不会修改CRM记录。

本文介绍如何连接Outlook、管理CRM连接、映射字段、同步活动和配置电子邮件选择退出。 若要首次连接CRM，请参阅[开始使用](getting-started.md#connect-your-crm)。

要使Marketo Qualifier分析和Salesforce或Microsoft Dynamics 365中的操作可用，请参阅[设置CRM插件](crm-plugin-setup.md)。

>[!IMPORTANT]
>
>Outlook连接为每个代表。 本文稍后介绍的CRM和合规性设置适用于整个组织。 要访问这些组织范围的设置，您必须属于`Marketo Qualifier`和`Marketo Qualifier Admins`用户组。 标准用户可以使用配置的CRM数据和过滤器，但无法更改设置。

## 连接Outlook

每个代表都连接自己的Outlook帐户：

1. Select **[!UICONTROL 连接Outlook]**。
1. 使用您的Microsoft帐户登录。
1. 审阅并批准请求的访问权限。

该连接允许Marketo Qualifier从您的邮箱发送、识别潜在客户回复的时间以及在您的日历上安排会议。

连接后，您可以批准允许Marketo Qualifier执行以下操作的访问权限：

* 识别来自潜在客户的回复。
* 代表您创建并发送电子邮件。
* 使用您的日历安排会议。
* 读取您的邮箱时区和工作时间以进行计划。
* 保持自动登录状态，以便这些功能可以继续工作，而无需您再次登录。

### Outlook审批（如果需要）

默认情况下，不需要管理员执行任何操作。 每位代表在连接Outlook时自行批准访问权限。

如果贵组织在Microsoft 365或Microsoft Entra中关闭了用户对第三方应用程序的同意，则Microsoft 365或Entra管理员必须针对整个组织批准一次Marketo Qualifier。 管理员在代表连接其Outlook帐户之前完成此审批。 在组织范围获得批准后，每个代表都可以连接其帐户。

### Marketo Qualifier如何处理您的邮箱数据

Marketo Qualifier只读取它发送的电子邮件回复，而不会读取收件箱的其他部分。 它不会将传入附件或电子邮件存储在活动参与之外。 存储的登录凭据将被加密。

## 打开CRM设置

在左侧导航中，展开&#x200B;**[!UICONTROL 管理]**，然后选择&#x200B;**[!UICONTROL 管理设置]**。 这些设置分为两个组：

| 组 | 项目 |
| --- | --- |
| **[!UICONTROL 集成]** | **[!UICONTROL CRM连接]**，**[!UICONTROL 知识中心]** |
| **[!UICONTROL 合规性]** | **[!UICONTROL 电子邮件设置]** |

有关知识中心，请参阅[构建知识中心行动手册](admin-settings.md#knowledge-center)。

## 管理CRM连接

Select **[!UICONTROL CRM连接]**。 该页面包含&#x200B;**[!UICONTROL Salesforce]**&#x200B;和&#x200B;**[!UICONTROL Microsoft]** (Microsoft Dynamics 365)的卡片。 每个信息卡都会显示以下状态之一：

| 状态 | 含义 |
| --- | --- |
| **[!UICONTROL 已连接]** | 连接处于活动状态并已验证。 |
| **[!UICONTROL 非活动]** | 没有为此CRM配置连接。 |
| **[!UICONTROL 所需的权限]** | 连接已验证，但缺少所需的范围。 卡片会列出缺少的范围。 |

>[!NOTE]
>
>一次只能有一个CRM处于活动状态。 当一个CRM连接时，另一个卡被禁用。 在连接其他CRM之前，请断开活动CRM的连接。

未配置的卡片显示&#x200B;**[!UICONTROL 连接]**。 已配置的卡片显示&#x200B;**[!UICONTROL 管理]**&#x200B;和具有&#x200B;**[!UICONTROL 编辑配置]**&#x200B;和&#x200B;**[!UICONTROL 断开连接]**&#x200B;的&#x200B;**[!UICONTROL 更多]**&#x200B;菜单。

### 连接或编辑连接

1. 要创建连接，请在CRM卡片中选择&#x200B;**[!UICONTROL 连接]**。 要更新现有连接，请选择&#x200B;**[!UICONTROL 更多]** > **[!UICONTROL 编辑配置]**。
1. 输入CRM管理员提供的凭据。

   >[!BEGINTABS]

   >[!TAB Salesforce]

   输入&#x200B;**[!UICONTROL 客户端ID（使用者密钥）]**、**[!UICONTROL 实例URL]**&#x200B;和&#x200B;**[!UICONTROL 客户端密钥]**。 使用规范实例URL表单`https://{{mydomain}}.my.salesforce.com`。

   ![Salesforce凭据](assets/crm-salesforce-config.png){width="800" zoomable="yes"}

   >[!TAB Microsoft Dynamics]

   输入&#x200B;**[!UICONTROL 客户端ID（使用者密钥）]**、**[!UICONTROL 租户ID]**、**[!UICONTROL Microsoft Dynamics实例URL]**&#x200B;和&#x200B;**[!UICONTROL 客户端密钥]**。 使用规范实例URL表单`https://{{mydomain}}.crm.dynamics.com`。

   >[!ENDTABS]

1. Select **[!UICONTROL 连接]**（编辑时为&#x200B;**[!UICONTROL 保存]**）。

如果Marketo Qualifier拒绝凭据，则会确定原因，例如凭据无效或过期、缺少权限或无法识别的Dynamics租户。 请更正该值并重试。

>[!IMPORTANT]
>
>不要通过电子邮件发送客户端密钥。 使用您组织批准的安全渠道与在Marketo Qualifier中进入凭据的人共享凭据。

### 断开连接

1. 在连接的CRM卡上，选择&#x200B;**[!UICONTROL 更多]** > **[!UICONTROL 断开连接]**。
1. 查看警告。 要确认，请选择&#x200B;**[!UICONTROL 断开连接]**。

>[!WARNING]
>
>断开CRM连接后，组织中所有潜在客户的出站工作流都会暂停，并且在您重新连接之前，不会有任何新潜在客户从您的CRM同步。

## 映射CRM字段（入站映射） {#map-crm-fields-inbound-mapping}

入站映射可控制Marketo Qualifier导入哪些CRM字段以及这些字段出现的位置。 字段将分组为多个部分，每个部分都属于一种实体类型。

![入站映射](assets/crm-conn-salesforce.png){width="800" zoomable="yes"}

1. 在连接的CRM信息卡上，选择&#x200B;**[!UICONTROL 管理]**。
1. 在&#x200B;**[!UICONTROL 入站映射]**&#x200B;选项卡上，选择&#x200B;**[!UICONTROL 添加节]**。

   ![添加分区](assets/crm-add-section.png){width="800" zoomable="yes"}

1. 在&#x200B;**Select部分**&#x200B;步骤中，选择实体类型，然后选择&#x200B;**[!UICONTROL 下一步]**：

   | 实体 | 显示其字段的位置 |
   | --- | --- |
   | **[!UICONTROL 潜在客户]** | 目标客户的&#x200B;**[!UICONTROL 人员]**&#x200B;选项卡。 |
   | **[!UICONTROL 联系人]** | 联系人记录。 映射的联系人字段也可以在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;列表中显示为列。 |
   | **[!UICONTROL 帐户]** | **[!UICONTROL 帐户]**&#x200B;选项卡。 查看[帐户](accounts.md)。 |
   | **[!UICONTROL 商机]** | 客户的机会详细信息。 |

1. 输入&#x200B;**[!UICONTROL 节名称]**&#x200B;和可选的&#x200B;**[!UICONTROL 描述]**。 然后选择&#x200B;**[!UICONTROL 下一步]**。
1. 在&#x200B;**[!UICONTROL 添加字段]**&#x200B;步骤中，要导入CRM字段，请搜索并选择它们。 然后，要继续，请选择&#x200B;**[!UICONTROL 下一步]**。 每个字段显示其&#x200B;**[!UICONTROL 显示名称]**、**[!UICONTROL 字段名称]**&#x200B;和&#x200B;**[!UICONTROL 数据类型]**。
1. 对于&#x200B;**[!UICONTROL 潜在客户]**、**[!UICONTROL 联系人]**、**[!UICONTROL 帐户]**&#x200B;和&#x200B;**[!UICONTROL 机会]**&#x200B;分区，为[潜在客户](prospects.md#filter-and-find-prospects)列表或[出站工作流目标](outbound-workflows.md#step-2-configure-targeting-filters)中代表所需的每个字段启用&#x200B;**[!UICONTROL 可筛选]**。

   支持的类型包括链接到其他CRM记录的字段（例如“所有者”、“创建者”、“促销活动”或“父帐户”）和编号字段（例如“否”）。 员工的ID。 如果某个字段的数据类型不支持过滤，或者该字段已用于其他部分，则无法使其可过滤。

   可过滤的帐户字段允许代表按其关联帐户的属性（如行业、地区或帐户类型）过滤联系人。 他们可以组合客户、联系人和机会筛选器以定义哪些联系人符合出站工作流的条件。 帐户字段筛选可用于Salesforce和Microsoft Dynamics 365。

   **[!UICONTROL 潜在客户]**&#x200B;列表中也提供了可过滤的联系人和帐户字段。 代表可以将这些字段与商机筛选器相结合，以按其链接的联系人和帐户中的详细信息查找商机。 相同的字段映射同时支持“潜在客户”和“联系人”列表。

   在&#x200B;**[!UICONTROL 我的Opportunity Contacts]**&#x200B;中，可筛选的Opportunity字段显示为单独的列，带有&#x200B;**[!UICONTROL 阶段(Opportunity)]**&#x200B;之类的标签。 后缀可将机会属性与关联联系人上的字段区分开来。

1. 在&#x200B;**[!UICONTROL 预览]**&#x200B;步骤中，确认您的选择并选择&#x200B;**[!UICONTROL 添加]**。

链接到其他CRM记录的字段在潜在客户列表、潜在客户页面和CRM个性化令牌的电子邮件中显示链接记录的名称。

要稍后更改节，请选择节卡片上的&#x200B;**[!UICONTROL 编辑]**。 要删除分区，请在分区卡中选择&#x200B;**[!UICONTROL 删除]**。 要删除单个字段，请在字段行中选择删除操作。 确认每次删除。

## 配置活动同步（出站映射） {#configure-activity-sync-outbound-mapping}

Activity Sync将Marketo Qualifier外联活动写入您的CRM和[!DNL Marketo Engage]。 已发送、已打开、已单击和已回复的电子邮件活动包括出站工作流名称。 预订的会议、LinkedIn InMails以及来自出站工作流的呼叫也会记录在Marketo Engage中匹配人员的&#x200B;**[!UICONTROL 活动日志]**&#x200B;中：

| 活动 | 记录时间 |
| --- | --- |
| **[!UICONTROL 已预订销售会议]** | 潜在客户通过代表的预订链接预订会议。 |
| **[!UICONTROL 销售LinkedIn活动]** | 代表将LinkedIn InMail任务标记为完成。 |
| **[!UICONTROL 销售电话]** | 代表将电话呼叫任务标记为完成。 |

这些销售活动包括“出站工作流”名称、代表以及会议时间、InMail内容或电话备注等详细信息。 它们会在后台自动记录，代表无需执行额外操作，并且可在所有生产地区使用：北美、欧洲、中东和非洲地区以及澳大利亚。

营销人员可以使用智能列表触发器和过滤器、营销活动、评分和报表中的活动。 例如，使用&#x200B;**[!UICONTROL 已预订的销售会议]**&#x200B;筛选器来查找在过去30天内从特定出站工作流预订了销售会议的人员。 会议活动还具有&#x200B;**[!UICONTROL Books Sales Meeting]**&#x200B;触发器和&#x200B;**[!UICONTROL Not Booked Sales Meeting]**&#x200B;筛选器。

要配置活动同步，请执行以下操作：

1. 在连接的CRM信息卡上，选择&#x200B;**[!UICONTROL 管理]**。
1. 打开&#x200B;**[!UICONTROL 出站映射]**&#x200B;选项卡。
1. 打开&#x200B;**[!UICONTROL 活动同步]**。 设置将立即保存。

关闭活动同步后，Marketo Qualifier将继续使用入站CRM数据，但不会将外联活动与CRM或Marketo同步。

>[!NOTE]
>
>活动同步需要CRM中的写入权限。 如果缺少所需的权限，则会禁用交换机，并且Marketo Qualifier会提示您联系管理员。 要授予活动写入权限，请与您的CRM管理员合作。

## 设置营销亮点 {#turn-on-marketo-engagement-filtering}

营销亮点使代表能够按实时[!DNL Marketo]参与度（如电子邮件打开数和点击数）查找潜在客户并确定其优先级。 请参阅[按营销亮点筛选](prospects.md#filter-by-marketing-highlights)。

将&#x200B;**[!UICONTROL 发送到Marketo Qualifier]**&#x200B;流程步骤添加到[!DNL Marketo Engage]中的触发器或批处理Smart Campaign，以发送符合条件的潜在客户，且没有要配置的webhook或API凭据。 有关先决条件和步骤，请参阅[设置营销亮点](marketing-highlights-setup.md)。

营销亮点适用于所有生产地区：北美、EMEA和澳大利亚。

## 配置全局电子邮件选择退出 {#configure-global-email-opt-out}

选择退出设置会在每封出站电子邮件后附加取消订阅页脚。 标准用户无法针对单个电子邮件将其关闭。

1. 在左侧导航中，展开&#x200B;**[!UICONTROL 管理]**，然后选择&#x200B;**[!UICONTROL 管理设置]**。
1. 在&#x200B;**[!UICONTROL 合规性]**&#x200B;下的Select **[!UICONTROL 电子邮件设置]**。
1. 打开每封电子邮件的&#x200B;**[!UICONTROL 包含选择退出链接]**。
1. 在&#x200B;**[!UICONTROL 选择退出消息模板]**&#x200B;中，输入页脚文本。 包含将显示可点击取消订阅链接的`{opt_out_link}`令牌。

   例如：`If you'd prefer not to receive these emails, you can {opt_out_link}.`

设置和模板会自动保存。

当目标客户选择链接时，Marketo Qualifier会停止向该目标客户发送电子邮件，并将选择退出状态同步到连接的CRM。 Marketo Qualifier还可以在潜在客户的电子邮件回复中识别明确的选择退出请求（如“请停止通过电子邮件发送我”或“取消订阅”），并自动将潜在客户标记为选择退出。 应用相同的&#x200B;**[!UICONTROL 选择退出]**&#x200B;状态和徽章，并且不再发送接触点。 无需其他设置。 未明确要求停止的回复（例如“当前未要求停止”）不被视为选择退出。 查看回复中的[选择退出请求](outbound-workflows.md#opt-out-requests-in-replies)。

## CRM访问范围

Marketo Qualifier读取它需要的CRM实体，并只回写定义的数据集：

* **读取** — 用户、联系人、所有者映射、潜在客户、客户、商机和活动。
* **写入** — 已记录外展活动（当[活动同步](#configure-activity-sync-outbound-mapping)开启时）和选择退出状态。

您的CRM管理员已在Salesforce或Dynamics中准备API访问权限。 然后，Marketo Qualifier管理员会连接CRM、映射入站字段并选择是否同步活动。 初始连接需要只读访问权限。 活动同步和选择退出写回需要相应的写访问权限。

>[!MORELIKETHIS]
>
>* [开始使用](getting-started.md)
>* [帐户](accounts.md)
