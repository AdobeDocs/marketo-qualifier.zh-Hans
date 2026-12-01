---
title: 管理员设置
description: 了解如何管理CRM字段、活动同步、电子邮件选择退出和其他[!DNL Adobe Marketo Qualifier]管理设置。
feature: Agentic AI, Sales Insights, Account Journeys
role: Admin
internal-label: Administration
autotag-review: '2026-10-08T17:58:28.029Z'
TQID: 'https://experienceleague.adobe.com/2eccZWj1XY7qP20n6GcnBe6PZwNkp0ALhZfOhljwZF8'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: f8f8b877-7295-5853-989f-e21f73bc94c4
    internal-label: Administration
  - id: ace0d1fc-8e69-4e6a-a442-37fc40985eea
    internal-label: Account Qualification Agent
subfeature_v2:
  - id: bdb3c167-3513-52b9-948f-cab8397ca360
    internal-label: Knowledge center
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 2185b47c53a2382dc2e6baa8bf62bb3118c4410a
workflow-type: tm+mt
source-wordcount: '1540'
ht-degree: 0%
---

# 管理员设置

使用&#x200B;**[!UICONTROL 管理员设置]**&#x200B;配置CRM集成、管理知识中心和配置电子邮件选择退出。

[!DNL Adobe Marketo Qualifier]它连接到Salesforce或Microsoft Dynamics 365。 该连接使Account Qualification Agent (AQA)可以一致地查看潜在客户、客户、联系人、活动和所有者。 Marketo Qualifier还可以将外联活动和选择退出状态写回CRM，并将外联活动与Marketo同步。

要配置CRM连接、字段映射和活动同步，请转到&#x200B;**[!UICONTROL 管理]** > **[!UICONTROL 管理员设置]** > **[!UICONTROL CRM连接]**。 标准用户可以使用配置的CRM数据和过滤器，但无法更改这些设置。 若要首次连接CRM，请参阅[开始使用](getting-started.md#connect-your-crm)。

>[!IMPORTANT]
>
>访问&#x200B;**[!UICONTROL 管理员设置]**&#x200B;需要`Marketo Qualifier`和`Marketo Qualifier Admins`用户组的成员资格。

## CRM MCP和嵌入式插件

Marketo Qualifier通过以下方式与您的CRM配合使用：

* **CRM MCP查询** — Account Qualification Agent查询实时CRM数据，以便回答和分析反映记录的当前状态。
* **嵌入式插件**—CRM插件在您的CRM中显示[!DNL Marketo Sales Insights] (MSI)分析和代理数据。 使用该插件向[!DNL Marketo Qualifier]添加潜在客户。 有关安装和Salesforce操作设置，请参阅[设置CRM插件](crm-plugin-setup.md)。
* **活动同步** — 当管理员打开&#x200B;**[!UICONTROL 活动同步]**&#x200B;时，外联活动将同步到CRM和Marketo。

### 在CRM插件中排定潜在客户的优先级

CRM插件提供了一个默认主页，代表可以在其中优先考虑潜在客户而不离开CRM。 可用的选项卡按源和意图组织工作：

* **[!UICONTROL 最佳匹配]** — 已准备好进行操作的潜在客户推荐。
* **[!UICONTROL 我的观察列表]** — 您正在跟踪的潜在客户。
* **[!UICONTROL Web活动]** — 来自已知潜在客户的最近网站访问。
* **[!UICONTROL 匿名Web活动]** — 来自未识别访客的访问。
* **[!UICONTROL 我的电子邮件]** — 与您的潜在客户关联的电子邮件参与度。
* **[!UICONTROL 网络研讨会]** — 网络研讨会注册和出席活动。

每个潜在客户都可以包括[!DNL Marketo]电子邮件预览、指向潜在客户详细信息的链接以及LinkedIn研究。 您可以访问的选项卡和数据取决于您的CRM插件配置。

## CRM访问范围

Marketo Qualifier从CRM中读取用户、联系人、所有者映射、潜在客户、帐户、机会和活动。 它只将记录的外联活动和选择退出状态写入CRM，并将外联活动同步到Marketo。 您的CRM管理员已在Salesforce或Dynamics中准备API访问权限。 然后，Marketo Qualifier管理员会连接CRM、映射入站字段并选择是否同步活动。

>[!NOTE]
>
>[开始使用](getting-started.md#connect-your-crm)中的凭据步骤描述了对CRM对象的读取权限。 要授予CRM配置所需的相应写入权限，请在打开活动同步或选择退出回写功能时与您的CRM管理员合作。

## 映射CRM字段（入站映射）

连接CRM后，为连接选择&#x200B;**[!UICONTROL 管理]**&#x200B;并打开&#x200B;**[!UICONTROL 入站映射]**。 入站映射控制Marketo Qualifier将哪些CRM字段拉入应用程序。

1. Select **[!UICONTROL 添加分区]**。
1. 输入节名称和说明。
1. Select一种实体类型。 默认情况下，系统选择&#x200B;**[!UICONTROL 潜在客户]**。 **[!UICONTROL 联系人]**、**[!UICONTROL 帐户]**&#x200B;和&#x200B;**[!UICONTROL 机会]**&#x200B;也可用。
1. 要导入CRM字段，请选择相应的字段。

   每个字段行显示其&#x200B;**[!UICONTROL 显示名称]**、**[!UICONTROL 字段名称]**&#x200B;和&#x200B;**[!UICONTROL 数据类型]**。

1. 针对您想要在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;列表和[出站工作流目标](outbound-workflows.md#step-2-configure-targeting-filters)中作为筛选器提供的每个潜在客户、联系人、帐户或机会字段，启用&#x200B;**[!UICONTROL 可筛选]**。

   支持的类型包括链接到其他CRM记录的字段：“所有者”、“促销活动”或“父帐户”，或者数值字段，如“否”。 员工的ID。 如果某个字段的数据类型支持过滤，或者该字段已在其他部分中使用，则该字段是可过滤的。

1. 预览该部分并选择&#x200B;**[!UICONTROL 添加]**。

映射的字段显示在Marketo Qualifier的相应区域中：

* 目标客户字段显示在&#x200B;**[!UICONTROL 人员]**&#x200B;选项卡上。
* 映射的联系人字段可在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;列表中显示为列。 可使用与&#x200B;**[!UICONTROL 联系人]**&#x200B;列表相同的设置，可过滤的联系人和帐户字段也可作为“潜在客户”过滤器。
* 帐户字段显示在&#x200B;**[!UICONTROL 帐户]**&#x200B;选项卡上。 在具有&#x200B;**[!UICONTROL 帐户]**&#x200B;实体类型的部分中，使字段可筛选，以便代表可以按其关联帐户的属性（如行业、区域或帐户类型）筛选联系人。
* 机会字段显示在&#x200B;**[!UICONTROL 帐户机会]**&#x200B;部分中。 可过滤的商机字段在&#x200B;**[!UICONTROL 我的商机联系人]**&#x200B;中也会显示为它们自己的列，并带有标签，如&#x200B;**[!UICONTROL 阶段（商机）]**，以便与联系人字段区分开。

链接到其他CRM记录的字段会在潜在客户列表、潜在客户页面和电子邮件个性化令牌中显示链接记录的名称。

帐户字段筛选可用于Salesforce和Microsoft Dynamics 365。 代表可以合并可过滤的客户、联系人和机会字段，以查找联系人并定义Outbound Workflow定位标准。

## 配置活动同步（出站映射）

活动同步将电子邮件活动和销售跟进从出站工作流写入[!DNL Marketo Engage]中的匹配人员。 除了跟踪电子邮件参与情况之外，当代表完成这些任务时，它会记录&#x200B;**[!UICONTROL 已预订的销售会议]**、**[!UICONTROL Sales LinkedIn活动]**&#x200B;和&#x200B;**[!UICONTROL 销售电话]**。

活动包括“出站工作流”名称、代表以及会议或任务详细信息。 营销人员可以在智能列表、营销策划、评分和报表中使用它们。 它们会在后台自动记录，并可在北美、欧洲、中东和非洲地区以及澳大利亚使用。 有关活动详细信息和智能列表示例，请参阅[配置活动同步](integrations.md#configure-activity-sync-outbound-mapping)。

1. 从&#x200B;**[!UICONTROL CRM连接]**&#x200B;中，为连接的CRM选择&#x200B;**[!UICONTROL 管理]**。
1. 打开&#x200B;**[!UICONTROL 出站映射]**。
1. 打开&#x200B;**[!UICONTROL 活动同步]**&#x200B;以将Marketo Qualifier外联活动同步回CRM和Marketo。

关闭活动同步后，Marketo Qualifier将继续使用入站CRM数据，但不会将外联活动与CRM或Marketo同步。

## 配置CRM同步规则

当潜在客户在出站工作流中移动时，Marketo Qualifier可以将潜在客户状态更新自动写回Salesforce和Microsoft Dynamics，以便代表不再手动更新CRM。

### CRM同步规则的用途

更新可以针对&#x200B;**[!UICONTROL 潜在客户]**、**[!UICONTROL 联系人]**、**[!UICONTROL 帐户]**&#x200B;或&#x200B;**[!UICONTROL 机会]**&#x200B;记录，而不仅仅是潜在客户。

更新将在以下出站工作流时刻触发：

* 已添加到工作流、已回复或已预订的会议
* 由代表删除，或工作流已完成，无回复
* 已选择退出或电子邮件已退回

字段值可以使用动态令牌进行个性化，以便CRM更新反映潜在客户的实际历程而不是静态值。 令牌可提供代表姓名、出站工作流名称以及会议日期和时间等详细信息。

只写入与CRM兼容的值，一个失败字段不会阻止其他字段，并且临时问题会自动重试。 每次更新都会进行跟踪，以便您能够查看已同步的内容以及需要注意的内容。

### 设置CRM同步规则

要设置CRM同步规则，请执行以下操作：

1. 在左侧导航中，展开&#x200B;**[!UICONTROL 管理]**，然后选择&#x200B;**[!UICONTROL 管理员设置]** > **[!UICONTROL CRM连接]**。
1. Select **[!UICONTROL 管理]**&#x200B;连接的CRM，然后选择&#x200B;**[!UICONTROL 同步规则]**。
1. 选择目标CRM实体和字段，将其映射到上面的工作流时刻，然后打开切换开关。

配置了CRM同步规则后，销售团队可以看到潜在客户、联系人、客户和商机的最新准确状态，从而减少数据滞后和手动工作。

## 构建知识中心行动手册 {#knowledge-center}

**[!UICONTROL 知识中心]**&#x200B;允许Account Qualification Agent (AQA)访问您的销售资料。 Marketo Qualifier使用这些资料来生成研究、资格鉴定见解和推广活动，以反映贵组织的销售方式。 只有管理员才能构建和管理行动手册。

![知识中心](assets/knowledge-center.png){width="800" zoomable="yes"}

1. 在左侧导航中，展开&#x200B;**[!UICONTROL 管理]**，选择&#x200B;**[!UICONTROL 管理员设置]**，然后选择&#x200B;**[!UICONTROL 知识中心]**。
1. 设置Marketo Qualifier用于调查您的公司和草稿电子邮件的&#x200B;**[!UICONTROL 公司名称]**&#x200B;和&#x200B;**[!UICONTROL 公司URL]**。
1. 以PDF、PPTX或DOCX格式上传销售重头戏、理想客户档案(ICP)、定位指南和其他销售宣传资料。
1. Select **[!UICONTROL 生成行动手册]**。

页面显示最近构建的剧本的状态，并提供上传内容后的下一个操作。 要在生成后检索最新状态，请选择&#x200B;**[!UICONTROL 刷新]**。

每个上载的文档还显示其处理状态（如&#x200B;**[!UICONTROL 就绪]**）以及上次更新的时间。

>[!NOTE]
>
>处理行动手册最多需要24小时。

当剧本准备就绪时，代表可以在两个地方使用它：

* **出站电子邮件提示** — 在接触点提示中，命名文档并描述要使用的上下文。 例如，输入`Use the ABC positioning guide from the Knowledge Center and focus on the security value proposition`。 请参阅[配置接触点](outbound-workflows.md#step-3-generate-and-review-touchpoints)。
* **AI聊天**：请参阅您问题中的知识中心。 例如，输入`From the Knowledge Center, help me position the security solution for ABC Corp before tomorrow's call`。 查看[人工智能聊天](ai-assistant.md)。

在这两种情况下，生成的内容都反映了行动手册中的消息传递，而不是通用研究。

## 配置全局电子邮件选择退出

1. 在左侧导航中，展开&#x200B;**[!UICONTROL 管理]**，然后选择&#x200B;**[!UICONTROL 管理设置]**。
1. 在&#x200B;**[!UICONTROL 合规性]**&#x200B;下的Select **[!UICONTROL 电子邮件设置]**。
1. 要将取消订阅页脚附加到出站电子邮件，请打开每封电子邮件中的&#x200B;**[!UICONTROL 包含选择退出链接]**。
1. 在&#x200B;**[!UICONTROL 选择退出消息模板]**&#x200B;中，输入页脚文本。 包含显示取消订阅链接的`{opt_out_link}`令牌。

设置会自动保存。

当目标客户选择链接时，Marketo Qualifier停止向该目标客户发送电子邮件，并将选择退出状态同步到连接的CRM。 Marketo Qualifier会识别潜在客户电子邮件回复中的选择退出请求（如“请停止通过电子邮件发送我”或“取消订阅”），并将潜在客户标记为选择退出。 应用相同的&#x200B;**[!UICONTROL 选择退出]**&#x200B;状态和徽章，并且不再发送接触点。 无需其他设置。 未明确要求停止的回复（例如“当前未要求停止”）不被视为选择退出。 查看回复中的[选择退出请求](outbound-workflows.md#opt-out-requests-in-replies)。

## 参考：示例API参数

您的CRM团队可以使用这些示例来确认是否返回预期的潜在客户字段。

### Dynamics OData示例

```text
$select=fullname,_ownerid_value,leadid,emailaddress1,jobtitle,statuscode,createdon,modifiedon,statecode
$filter=_ownerid_value eq '<crmUserId>' [AND additional filters]
$expand=Lead_ActivityPointers(...),parentaccountid(...)
$orderby=modifiedon desc
```

### Salesforce SOQL示例

```sql
SELECT Id, Salutation, FirstName, LastName, Name, Title, Company, Email,
  LeadSource, Status, OwnerId, LastModifiedDate, LastActivityDate, CreatedDate,
  (SELECT Id, Subject, ActivityDate, Status FROM Tasks ORDER BY ActivityDate DESC LIMIT 1),
  (SELECT Id, Subject, ActivityDateTime FROM Events ORDER BY ActivityDateTime DESC LIMIT 1)
FROM Lead
WHERE OwnerId = '<crmUserId>' AND IsDeleted = false
ORDER BY LastModifiedDate DESC
```

>[!MORELIKETHIS]
>
>* [开始使用](getting-started.md)
>* [潜在客户](prospects.md)
