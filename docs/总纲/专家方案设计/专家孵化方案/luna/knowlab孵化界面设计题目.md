# KnowLab 孵化界面设计题目

**题目：怎样让一位懂业务、第一次使用 KnowLab 的作者，只通过前端，从空稿独立孵化出可用的工具方法或专家方法？** 范围从新建方法开始，经过填写、保存、重开、修改、规划或编写做法、实测试跑，直到形成自用版本，或按实际目的回填父步骤、公开上架。请依据以下项目要求和现状独立设计。文中字段名供核对源码，作者面对的是业务问题。

## 一、项目要求

### 1. 体系正确运行优先，新手可独立完成其次

- **契约由平台定义。** 平台规定五要素的结构、合法类型、引用关系、执行边界和证据要求。作者选择方法类型、决定业务内容，并可在允许的位置增加输入、输出、对象中的业务字段、交付、步骤和规则。例如两份回执都可以属于“核验回执”，同时具有不同的交付条件、输出来源和验收口径。
- **表单与草稿字段一一对应。** 每个由作者决定的契约值，在表单定义中绑定到具体记录和字段，每个决定有唯一写入位置。作者可以用自然语言填写某个字段，系统必须知道他正在改哪一项。新增、改名、换序、删除、切换语言、保存和重开后，相关引用均须准确。平台生成稳定标识，按明确业务依据确定受控语义类别；依据不足时由作者补足。
- **普通作者可以经前端做完属于自己的工作。** 作者无需先学 JSON、端口标识、语义域编码或流程图语法，亦无需请工程师写脚本补草稿。业务本身若需要专用脚本，提供有权使用的实现属于另一项工作。新手体验须保全五要素、高级配置和下游运行能力；某个要求若暂时只能精确编辑，优先保全其含义。
- **可以分次工作。** 已填写、已保存、待补、待作者确认、已通过试跑等状态应各有依据。刷新、离开后重开、发生修订冲突以及模型建议返回前草稿被改过时，作者要能辨认当前有效内容、本次改动及其确认范围。实际授权、执行结果和市场状态由对应系统提供。

### 2. 工坊范围及已确定的页面职责

KnowLab 负责作者建稿、确认和版本操作；KnowBench 提供规划及运行能力、核权并产生实跑证据；KnowMart 管理市场挂牌。项目已确定新建时按方法类型和名称进入契约首页，无需先理解 S1–S4 工程样板。工坊包括以下八个标签，作者可以直接进入有关详情。

| 标签 | 必须承载的业务责任 |
|---|---|
| 五要素契约（首页） | 以方法名称为标题，显示类型、修订、五项约定和两视图的摘要，说明待办、作者确认及当前证据。摘要供人阅读，由后端按固定规则从同一修订生成，保留交付条件等重要限定。编辑进入相应详情。 |
| ① 能力声明 | 作者定义名称、用途、适用前提、排除边界，以及逐项承诺的内容、结构、交付方式和条件。平台保存稳定的承诺标识。能力声明供目录、市场、规划和业务验收使用。 |
| ② 调用与权限 | 作者声明谁可以发起、完成方法需要哪些能力与操作、哪些资源和字段可用于何种目的。区分作者声明的上限、子步骤带来的要求和运行时资源持有人实际授予的范围。 |
| ③ 如何做 | 工具作者写明或核对直接做法及其输入输出；专家作者让模型规划并审阅步骤、依赖、输入来源和对外导出。作者能判断自己的每项交付由什么产生，能确认、修改或要求重拟。 |
| ④ 验收与实测 | 作者定义每项承诺怎样算合格、依据什么输出和证据、哪些要求能自动检查、未通过怎样处置。作者能建立试跑用例，指定输入、预期和所覆盖的承诺，并读懂实际结果与治理核验结论。 |
| ⑤ 审批要求 | 声明哪些操作需要确认、适用范围、批准前展示什么、拒绝后怎样处置。平台强制要求、作者规则及当次运行中有权作决定的人要能区分。 |
| 输入与交付（两视图） | 独立的只读详情，由后端随草稿修订生成。说明委托人要提供什么、可以收到什么、各项在什么条件下存在。作者承诺、做法定义的公开接口和本次实测产物各有来源。 |
| 冻结、回填与上架 | 作者按目的形成不可变的精确版本、把子版本用于父方法对应步骤，或前往市场公开挂牌。私用、公开、父稿和市场各自的先决条件、操作结果及证据须清楚。 |

### 3. 两类方法与设计边界

同一个业务目标可以由工具方法或专家方法完成，类型由作者决定。工具方法直接实现目标。工坊的纯指令正文是给模型的提示词；脚本和技能包由方法与技能管理中心登记、安装及维护。获准工具进入可选目录，运行时的选用、参数、核权和宿主执行须可追溯。作者应能知道当前工具所需的输入和实际输出。**工具内部需要什么数据、是否通过绑定取数方法取得、委托人应提供什么，是三个不同的问题。取数与绑定的架构由 Carbon 另行定稿。**

专家方法通过编排已获准的方法实现目标。沿用既有递归规划和递归执行架构，模型根据目标、交付与可用目录决定方法组合及原语。四个原语是顺序串联、并行分叉与汇合、条件分支、有界集合映射。平台按契约编译和核验；作者审定具体做法。题目适用于不同业务及模型，不能把某项财务交付名、某种原语或一组固定步骤写成所有方法的前提。用模型规划、重拟或试跑涉及真实费用，作者应能了解范围、费用上限、进度和已有实耗。

## 二、现状问题

以下事实来自既有四标签工坊、相关服务源码及现场样例。既有证据覆盖到哪里，决定了还有什么问题需要设计。

### 1. 新建、字段和保存

1. **能打开一份完整样例，不能据此判断新作者能否建出同样的草稿。** 现有常规新建流程默认选择样板并带入交付和校验。S01「核验结果汇总」的准备脚本还从冻结的 v2 复制底稿，修改做法、输入输出、权限和审批。已有双项、全项、缺件试跑回执，但普通作者从空稿建立这些业务决定的路径尚未得到同样验证。[新建入口](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L83) · [草稿创建](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/application/services/method_drafts.py#L200) · [S01 底稿准备](M02验收样表/工具实现/prepare_scoped_collector.py) · [现场记录](M02验收样表/S01按范围汇总与双交付现场验收.json)
2. **保存与确认的范围难以判断。** 共用保存函数一次提交多个要素，部分操作携带全部待确认路径。后端检查修订并按已有粒度记录出处。作者只改一条交付条件、另一个窗口正在改权限、还有一份模型建议待定时，哪些值被保存和确认，必须能说清。[工坊保存请求](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L552) · [修订和确认路径](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/application/services/method_drafts.py#L335)
3. **空稿与“填了一半的条目”受不同约束。** 草稿允许交付列表为空、做法缺省。单条承诺一旦进入契约，需要语义域和结构；条件交付还需条件说明。验收规则至少引用一个输出。作者今天只写了回执名称、明天才知道条件，现有契约校验本身无法证明这段进度可跨会话恢复。[交付与草稿字段](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/formal_method.py#L1300) · [验收规则](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/formal_method.py#L1129)

### 2. 能力声明、两视图与状态

旧页把用途、承诺、发起方和部分校验放在一起，界面直接出现“承诺槽标识”“受控语义域”“驱动返回视图”、内部公式标记及 JSON。仅凭“核验结果”四字，也无法确定作者想交付原始回执，还是根据回执另制一份报告。草稿支持“每次必交、按条件交付、允许部分交付”；当前转换为正式定义时，仅条件交付生成专门的条件记录。三种模式能否一直准确表达至运行与验收，需分别判断。[交付模式与定义转换](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/formal_method.py#L1300)

已有两视图由后端计算。没有做法时，返回清单可用承诺作预览；有了做法后，工具取其接口，专家取调用方输入绑定和显式导出，再按验收规则检查承诺的来源。作者可以承诺两项，当前做法却只导出一项。旧页底栏同时显示作者出处、契约闭合和两份清单；草稿投影的闭合标志并不核对冻结需要的全部运行证据。读者容易把“承诺了”“做法能产出”“试跑实际收到”“本版可冻结”理解成同一状态。[承诺与输出对齐](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/formal_method.py#L1670) · [冻结条件](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/application/services/formal_methods.py#L1043)

### 3. 工具做法、专家规划与中断

- 工具页并列“脚本／指令”，可内联登记正文并选择实现源。选择实现时有已有输入就沿用，没有则默认一个文本输入，输出可按承诺预填。草稿中已有“委托清单”和多份回执，不等于空稿作者能在界面逐项声明或核对这些真实接口。[工具方法表单](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L1033)
- 专家页已有模型拟稿、规划树、步骤审阅、局部重拟及导出信息。双交付现场记录证明模型能在已有交付声明、做法为空时规划出两个独立核验和一个汇总步骤。页面同时出现轮次理由、顺序编号、技术别名、过期提示及整段编排 JSON，作者难以辨认步骤间的真实依赖、正在审阅哪一版及最终交付的条件。审阅时逐步修改的文字会拼入总指令，正式步骤没有独立的业务说明字段。[审阅面板](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/selection-panel.tsx#L324) · [步骤契约](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/formal_method.py#L562) · [总指令的形成](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/selection.py#L764)
- **从空稿可能遇到先后依赖。** ③采用建议的表单从④读取验收口径和证据，模板有空值时确认按钮不可用。此时④的一条完整规则又需要引用公开输出。已有预填规则的专家样例无法检验普通作者在④为空时能走到哪一步。[确认模板](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L1012) · [确认条件](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/selection-panel.tsx#L429)
- 规划可能返回待澄清、能力缺口或可采用建议，也可能中断、用尽预算。当前从规划树“单独孵化”跳转，只带标题、用途及类型；正式子稿派生却要求父稿已有编排和对应步骤。仅有规划节点时，作者如何继续原问题、子版本完成后回到哪里，尚未走通与已有父步骤相同的链路。刷新和重试还涉及辨认既有轮次与新的付费调用。[轮次与规划树入口](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/selection-panel.tsx#L172) · [子稿派生条件](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/application/services/method_drafts.py#L485)

### 4. 权限、审批和实测

- **权限由谁声明、由谁实际批准。** 旧工坊可写“允许发起方”，但工具表单的保存请求没有提交完整权限上限和审批规则，绑定实现时还可能初始化为空的权限引用。专家子步骤又会带来权限和审批要求。作者需知道每项要求的来源、影响的操作、资源和数据范围，以及某一步为何超出所声明的上限。运行时授权与批准另有证据。[现有保存范围](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L552) · [实现的权限引用](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L1141)
- **声明的审批选项与实际效果须对应。** 运行端已有委托范围内整体确认和逐动作确认，外部写入、发送受强制约束。审批时机字段可以是说明文字；它本身不执行金额阈值等条件。对于同一权限下的不同操作、作者要求预览的字段，以及拒绝后暂停或失败的处置，已有实现证据不足以一概保证所有路径的效果。审批契约也没有部门主管或多级审批链字段。[运行时核对操作与批准范围](https://github.com/sunmoonlion/knowbench-backend/blob/fc7535e5e87cf2c53fde35c337d6411df13eefac/app/app/application/workbench/formal_host_calls.py#L561) · [审批规则结构](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/domain/knowbots/formal_method.py#L1140)
- **验收文字、自动检查和试跑预期容易混淆。** 旧界面的算子选择和 JSON 编辑可能作用于同一组规则。规则还包括承诺、所核对的输出、业务判据、证据和失败处置。举例说，期初余额 102、对照余额 100，约定差额为 +2，实际回执为 −2。此时结构合法、回执非空和治理核验通过，仍可与业务数值错误同时成立。现有数值算子能比较已有值；不同执行路径是否逐条执行已配置检查、失败后怎样处理，要以实际运行记录判断。目前宿主工具和专家根输出已有显式检查，独立纯指令路径中能看到输出结构校验，尚未核实有同一组逐项检查的执行回执。[数值算子](https://github.com/sunmoonlion/knowbench-backend/blob/fc7535e5e87cf2c53fde35c337d6411df13eefac/app/app/domain/workbench/formal_method_plan_generated.py#L175) · [专家输出检查](https://github.com/sunmoonlion/knowbench-backend/blob/fc7535e5e87cf2c53fde35c337d6411df13eefac/app/app/application/workbench/formal_orchestration_execution.py#L1039) · [纯指令结果处理](https://github.com/sunmoonlion/knowbench-backend/blob/fc7535e5e87cf2c53fde35c337d6411df13eefac/app/app/application/workbench/instruction_runner.py#L354)
- **从表单独立建立试跑用例仍有缺口。** 已有示例输入、承诺勾选及逐条断言结果。现有简化编辑针对顶层字段；多行披露数据、嵌套回执中的“差额元”、一例核对两份同类型回执等情况涉及更细的字段与引用。勾选覆盖某项承诺、本次用例通过、受信回执证明该承诺得到业务核验，各自需要不同的依据。[现有示例编辑](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/trial-example.tsx#L128) · [用例与覆盖字段](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/formal-method-execution.tsx#L180)

### 5. 从试跑到可用版本

旧工坊最后一页同时提供冻结、自用收录、跳转市场和回填父稿。结构闭合、该修订准入、试跑覆盖承诺、自用或公开冻结、市场实际上架有不同条件。改过做法、来源、调用范围或依赖后，旧回执仍属于原修订；父稿也可能在子稿冻结前被改动。仅完成冻结或打开店铺不能证明市场已挂牌，子版本冻结也不能证明父步骤已成功回填。普通作者需要知道当前目的已经完成到哪里、哪些证据仍适用，以及失败后还能从哪里继续。[现有版本操作](https://github.com/sunmoonlion/knowlab-web-frontend/blob/3e8f467ba0d66a680907a040573c2a25cdfc65c2/app/components/knowbots/method-studio.tsx#L1397) · [回执匹配](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/application/services/formal_methods.py#L847) · [父稿回填](https://github.com/sunmoonlion/knowlab-backend/blob/1488223e0d113dd50f1f8ea64bcacab723b79d13/app/app/application/services/method_drafts.py#L602)
