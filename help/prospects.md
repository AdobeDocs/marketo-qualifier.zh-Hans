---
title: '[!DNL Adobe Marketo Qualifier]中的潜在客户'
description: 了解如何在[!DNL Adobe Marketo Qualifier]中从CRM、导入和手动添加的来源构建潜在客户列表、筛选潜在客户以及查看潜在客户详细信息。
feature: Agentic AI, Sales Insights, Account Journeys
role: User
TQID: 'https://experienceleague.adobe.com/zf2H5rq1JlIT26LqLPMrm2Mq3tSIrLOiTEw6BXb1w2U'
product_v2:
  - id: d98caee2-fd67-486e-9513-36435358ebff
    internal-label: Marketo Qualifier
feature_v2:
  - id: da87d43a-78d4-4b1e-bb4a-743cbd343472
    internal-label: Prospects
subfeature_v2:
  - id: 6aa13f53-6e49-5228-b98a-64c9ebe5af74
    internal-label: Contacts
  - id: 4143255e-1853-5eb6-a189-dece7126669f
    internal-label: Leads
  - id: 78e1f6f5-7122-5e4d-81c3-d3a90e954414
    internal-label: People lists
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: fd2e3797-f2ea-4b36-a9af-52acf5e90513
    internal-label: Customer profiles
source-git-commit: 2185b47c53a2382dc2e6baa8bf62bb3118c4410a
workflow-type: tm+mt
source-wordcount: '1339'
ht-degree: 0%
---

# 潜在客户

要查看您可以访问的潜在客户和联系人，请在左侧导航中选择&#x200B;**[!UICONTROL 潜在客户]**。 使用列表可查看每个潜在客户的状态和最新活动。

链接到记录（如“所有者”、“创建者”、“促销活动”或“父帐户”）的CRM字段会显示链接记录的名称。

![显示潜在客户管理的潜在客户状态和最后一个活动的潜在客户表](./assets/prospects.png){width="800" zoomable="yes"}

* 在连接的CRM中分配给您的&#x200B;**[!UICONTROL 潜在客户]**&#x200B;潜在客户，包括来自每个潜在客户链接联系人的详细信息（如果可用）。
* 在连接的CRM中分配给您的&#x200B;**[!UICONTROL 联系人]**&#x200B;联系人，包括其关联帐户。 联系人详细信息还包括所有者的姓名。 这些详细信息适用于Salesforce和Microsoft Dynamics 365。
* 从Marketo Engage发送的&#x200B;**[!UICONTROL 营销亮点]**&#x200B;潜在客户触发器或批量智能营销活动，包括电子邮件打开数或点击数等参与度。
* **[!UICONTROL 人员列表]**&#x200B;您手动导入或添加的潜在客户。

## 在潜在客户列表中显示联系人详细信息

**[!UICONTROL 潜在客户]**&#x200B;列表可以显示每个潜在客户链接联系人的详细信息以及潜在客户字段。 这些详细信息包括联系人的姓名、电子邮件、职务、电话、所有者、创建和更新日期以及管理员映射的字段。

1. 在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;列表中，打开&#x200B;**[!UICONTROL 查看设置]**。
1. 显示并重新排序所需的联系人列。
1. 若要将联系人列淡化，以便容易区别于潜在客户列，请选择&#x200B;**[!UICONTROL 从Contacts]**&#x200B;中突出显示列。

与潜在客户列共享名称的联系人列使用其源进行标记，如&#x200B;**[!UICONTROL 职务（联系人）]**。

提供了Salesforce和Microsoft Dynamics 365的链接联系人详细信息。 在Salesforce中，联系人详细信息可用于已转换为联系人的潜在客户。

## 查看目标客户上下文并导出列表

潜在客户列表汇总了其他上下文是否可用于个性化外联。 列表上方的摘要显示了每个状态的潜在客户数量，上下文列显示了每个潜在客户的状态：

* **[!UICONTROL 已应用]**&#x200B;可用的上下文已应用于潜在客户。
* **[!UICONTROL 部分]**&#x200B;只应用了部分可用上下文。
* **[!UICONTROL 缺失]**&#x200B;没有可用的其他上下文。

要将当前目标客户列表下载为CSV文件，请选择&#x200B;**[!UICONTROL 导出CSV]**。

## 构建潜在客户列表

潜在客户列表将来自多个来源的人员组合在一起：

* **CRM潜在客户**—[!DNL Adobe Marketo Qualifier]自动导入分配给连接用户的潜在客户和联系人。 查看[集成](integrations.md)。
* **导入的潜在客户** — 从CSV文件导入的潜在客户。
* **手动添加潜在客户** — 单个潜在客户已添加到Marketo Qualifier中。

要添加不来自您的CRM的潜在客户，请执行以下操作：

1. 在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;页面上，选择&#x200B;**[!UICONTROL 人员列表]**。

   ![人员列表](assets/prospects-people-list.png){width="800" zoomable="yes"}

1. Select **[!UICONTROL +添加人员]**，然后选择&#x200B;**[!UICONTROL 导入CSV]**&#x200B;或&#x200B;**[!UICONTROL 添加人员]**。

   * 对于CSV导入，请上传`firstname,email`格式的CSV。
     名字和电子邮件为必填项。 姓氏是可选的。 CSV模板不包括CRM商机ID列，但您可以在导入之前将该列及其值添加到文件中。 如果导入失败，请查看错误消息以了解要更正的字段或值，然后再次上传文件。
     映射自定义或附加CSV字段，而不仅仅是标准字段。 Marketo Qualifier会将这些值保存到每个潜在客户中，并在以后提供这些值，包括生成[电子邮件](outbound-workflows.md#step-5-add-prospects-and-start-email-generation)。
   * 要手动添加人员，请在表单中输入其详细信息。

1. 选择&#x200B;**[!UICONTROL 保存]**。

## 筛选和查找潜在客户

要缩小列表范围，请选择&#x200B;**[!UICONTROL 筛选器]**。 您可以按以下项过滤：

* 出站工作流状态
* 创建者
* 作业名称
* 帐户
* 源
* 上次更新时间

在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;和&#x200B;**[!UICONTROL 联系人]**&#x200B;列表中，文本筛选器（如&#x200B;**[!UICONTROL 工作标题]**&#x200B;和&#x200B;**[!UICONTROL 电子邮件]**）使用包含运算符接受最多五个值。 键入值并按Enter，然后添加下一个值。 结果包括与任何值匹配的潜在客户。 例如，包含`manager`和`director`的职称筛选器返回职称包含任一单词的潜在客户。 此筛选器适用于Salesforce和Microsoft Dynamics 365，并且在[出站工作流目标](outbound-workflows.md#step-2-configure-targeting-filters)中可以使用相同的筛选器。

管理员还可以使映射的CRM字段可用作过滤器。 在&#x200B;**[!UICONTROL 管理员设置]**&#x200B;中，为用户用于查找潜在客户的每个字段打开&#x200B;**[!UICONTROL 可筛选]**。 查看[映射CRM字段](integrations.md#map-crm-fields-inbound-mapping)。

支持的字段包括链接到其他CRM记录的字段和编号字段。 按记录的名称筛选链接的字段，例如&#x200B;**[!UICONTROL Campaign]**&#x200B;包含`Webinar`或&#x200B;**[!UICONTROL 创建者]**&#x200B;为`Jane`。 使用数字字段，如&#x200B;**[!UICONTROL 否。 员工]**，以按公司规模或其他计数缩小潜在客户。 将这些条件与其他CRM筛选器组合，或在[出站工作流目标](outbound-workflows.md#step-2-configure-targeting-filters)中使用它们。

在&#x200B;**[!UICONTROL 潜在客户]**&#x200B;列表中，您可以按潜在客户链接联系人和帐户中的字段进行筛选，并将其与潜在客户筛选条件相结合。 管理员使用与&#x200B;**[!UICONTROL 联系人]**&#x200B;列表相同的字段映射来选择可过滤的联系人和帐户字段。

在&#x200B;**[!UICONTROL 我的机会联系人]**&#x200B;中，您还可以按联系人关联机会中的字段筛选联系人，如阶段、类型和关闭日期。 机会字段具有标签，例如&#x200B;**[!UICONTROL 阶段（机会）]**，这会将它们与联系人字段区分开来。 您的管理员控制哪些机会字段可用作过滤器。

您还可以按联系人关联帐户中的字段（如行业、地区或帐户类型）筛选联系人。 管理员选择可过滤的帐户字段。 合并客户、联系人和机会过滤器，以查找特定行业中处于特定角色的联系人。 帐户字段筛选适用于Salesforce和Microsoft Dynamics 365，并且相同的字段可用于[出站工作流目标](outbound-workflows.md#step-2-configure-targeting-filters)。

帐户字段可以包含链接的记录，如帐户的&#x200B;**[!UICONTROL 创建者]**。 在&#x200B;**[!UICONTROL 所有]**、**[!UICONTROL 我的联系人]**&#x200B;和&#x200B;**[!UICONTROL 我的机会联系人]**&#x200B;视图中，可以按联系人的帐户链接记录筛选联系人。

### 按营销亮点过滤

查看从[!DNL Marketo Engage]发送的潜在客户并排定其优先级，包括电子邮件活动、Web访问和表单填写。 触发营销活动在运行时发送参与，批量营销活动在每次运行时发送符合条件的潜在客户。

要按营销亮点筛选潜在客户，请执行以下操作：

1. Select **[!UICONTROL 筛选器]**。
1. 添加营销亮点过滤器并设置活动类型、营销活动或其他属性，以重点关注重要的参与。

每个潜在客户显示其最新的[!DNL Marketo]活动以及最近的历史记录。 该活动可显示商机的到达方式，例如&#x200B;**[!UICONTROL 从批次营销活动]**&#x200B;添加。

营销亮点适用于所有生产区域。 要通过&#x200B;**[!UICONTROL 发送至Marketo Qualifier]**&#x200B;流程步骤发送潜在客户，请参阅[设置营销亮点](marketing-highlights-setup.md)。

## 查看目标客户详细信息

要打开目标客户配置文件，请选择目标客户。 在联系潜在客户之前查看相关信息：

* **AI人员摘要** — 商机或联系人及其最近参与的AI写入快照。 在查看各个活动之前，使用摘要快速了解相关人员。 运行[!DNL Marketo Optimizer] Prime或Ultimate的实例上提供了AI人员摘要。
* **活动列表** — 按时间顺序排列的列表，显示过去90天的营销活动。
* **时间线视图** — 一个可视化时间线，可跨渠道显示过去90天的营销参与。
* **已查看内容** — 潜在客户查看的网页和资产。 要打开项目，请选择该项目。

### 生成会议准备

除了现用AI人员摘要之外，您还可以从&#x200B;**[!UICONTROL 会议研究]**&#x200B;选项卡（**[!UICONTROL 帐户研究]**&#x200B;旁边）生成针对特定即将到来的呼叫定制的会议准备。

“会议准备”将有关潜在客户及其公司的Web调查与有关使用您销售产品的同类客户的案例分析中的证据结合起来。 案例研究谈话要点可包括可衡量的客户结果。 这些资料来源被合并成一个简短，按相关性排列谈话要点。 每个谈话要点都表明它是来自案例研究、网络研究还是两者兼而有之。 如果没有相关的案例研究证据，则会议准备使用Web研究。

* **基于目标** — 如果潜在客户注册了正在运行的出站工作流，请选择它。 准备工作将与该叫客工作流的目标保持一致，如预订会议或重新吸引潜在客户。
* **自定义提示** — 输入您要准备的主题，例如`Focus on renewal risk`或`Prepare for a technical deep dive with their IT leader`。 准备与您的提示相匹配。 当目标客户不在正在运行的出站工作流中时，自定义提示选项可用。

此简介将持续遵循您选择的出站工作流目标或自定义提示。 生成会议准备的方式不会改变。

>[!MORELIKETHIS]
>
>* [帐户](accounts.md)
>* [出站工作流](outbound-workflows.md)
>* [AI聊天](ai-assistant.md)
