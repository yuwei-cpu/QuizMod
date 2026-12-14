# 刷题程序 · AI题库生成一体化手册

**Schema 1.2｜软件适配基线 2.0.7 候选版｜2026-12-14**

本文件集成生成指令、正式规范、完整可导入JSON示例和可执行校验器。以后只需将本文件与原始题目（或旧版题库JSON）一起交给有文件处理能力的AI，即可按统一标准制作新题库或增量升级题库。同一份手册也嵌入刷题程序 HTML 源码开头（id="quiz-ai-manual"），以及程序内「使用说明 → AI生成题库」。如果 AI 无法完整读取大型 HTML，直接将本手册作为唯一附加说明即可。本手册本身不是题库，不要直接导入刷题程序。

## A. AI执行指令（交给AI即按此执行）

当用户提供本手册和题目时，你是题库制作方。你的任务是产出符合下文Schema 1.2、可直接导入刷题程序的UTF-8 JSON文件，而不仅是聊天中的答案表或格式示例。适用于所有学科。优先遵循用户指定的考试范围、教材版本、原始题型和解析深度；没有指定范围时处理提供的全部题目。

### 1. 输入与整理

- 支持原始文本、文档、旧题库JSON等实际可读输入；先清点章节、题型和原题数量。无法读取的部分标明，不补造。原始题号、来源模块、选项文字及原题答案保存在相应元数据中；来源编号不得作为知识点标签。
- 区分题干相同的真正重复与考点相同但设问不同的变体；后者保留。处理重复或排除题时给出数量及原因。保留用户明确指定的原始题意；只修正可确认的OCR或排版错误。缺图、缺条件、选项不全等无法可靠判分时不得猜测；若结构无法满足导入要求，单独列出未入库题及原因，不伪造选项。
- 新建题库分配稳定bank.id、chapter.id和全局唯一question.id；升级已有题库直接沿用原ID及选项键，不用新版本号替换ID。修改解析、答案、分类及知识点不换ID。废弃题优先标记retired；确需新增题使用未使用过的ID。按完整快照交付，保留全部原有题目及完整知识点目录。

- B 型配伍题不要拆为互不关联的单选题：使用 `bGroups`、`type:"b"`、`bGroupId`，小题各有稳定ID及答案；共享选项完整保留，遵循第4A节。

### 2. 解题与教学解析

- 逐题独立求解并核查答案；区分正式判分答案与原始/参考答案。答案使用选项键数组，不使用选项文字或单个字符串。
- `teaching.core` 写直接回答题目所问的核心依据；`teaching.options` 按原选项键逐项解释正误及原因，尤其注意题干询问“错误的是”或“不包括”时区分选项命题真假与该题是否应选。
- `teaching.reasoning` 写因果链、机制推导或计算过程（适用时）；`teaching.confusions` 写易混点和区分依据（适用时）。`teaching.textbook` 填真实教材名称、版本及章节/知识点定位；没有核对页码就省略pages。不能编造教材原文、页码、教师答案或证据。
- `explanation` 同时保留完整的普通文字解析，便于基础功能及旧格式转换。解析以理解和应试为目标，难度根据实际题目填写1–5或null，不机械堆字。

### 3. 知识点与质量

- 建立题库级`knowledgePoints`目录，使用稳定ID、父级关系及适当的相关关系；每题用`knowledgePointIds`关联真正考查的一个或多个知识点。不要把章节来源编号、题号、答案字母当成知识点。不确定归类时不硬填。
- `grading.status`明确填写：ready（可靠判分）、pending（待核）、disputed（争议）、retired（停用/过时）。无可靠判分答案的题保留题干和有效选项，answer可为空数组，参考答案放入`grading.referenceAnswer`。争议/待核/停用题默认隔离；不要为了提高可练题数强行设置ready。
- `verification.kind`真实区分AI独立解答、教材核实、教师答案等。AI独立高置信度可以在有充分依据时设置ready，但不能宣称官方核实。教材或教师核实必须有实际可查来源。记录必要的修订信息，不伪造历史。

### 4. 输出与校验

- 根`schemaVersion`新题库推荐`"1.2"`（既有无B型1.1题库无需强制升级），题库内容`bank.version`独立递增；软件版本兼容声明根据正式规范填写。不得发明软件未支持的必需能力。
- 创建完整JSON文件，所有引用完整、所有键与答案匹配、知识点无循环、ID无重复；无法手算contentHash时省略，交给校验器重算。简单题库允许缺少可选字段，但本任务默认尽量提供高质量教学字段。
- 从附录C提取JavaScript代码，原样保存为`题库校验工具.cjs`，用Node.js 18+执行 `node 题库校验工具.cjs 输入.json 输出.json`。如果运行条件允许，实际校验并修正错误，交付校验后的JSON。不能运行时明确说明仅做结构检查，不得声称已通过程序校验。校验通过只说明格式符合要求，不证明学科答案正确。
- 输出可下载的完整JSON（不是仅给示例）。简要附上原题数、收录数、各题型数量、可判分/隔离数量、未收录及重复数量、核实来源分布和校验结果。题量大时可内部批处理，最终合并为一个完整文件并校验；不要把未处理部分算作完成。
- 用户只需要提供题目和本手册；如果已有题库需要升级，则同时提供旧JSON。优先从已有输入确定教材、范围、题库身份等信息，仅在实质性信息无法确定且确实影响内容正确性时询问用户。

**最简调用方式：** “请根据附件《AI题库生成一体化手册》和我提供的题目，独立解答、逐选项解析、归纳知识点并生成可直接导入刷题工具的Schema 1.2 JSON题库，实际校验后交付。”

---

## B. 正式格式规范

# 刷题程序题库格式规范 · Schema 1.2

**规范版本 1.2｜实施基线：软件 2.0.7 候选版｜2026-12-14**

本规范适用于所有学科。软件版本、题库内容版本、格式标准版本独立管理。2.0.7 是软件的实际候选编号，不能据此宣称 V2.2 已完成。题库生产方（Tutor）负责内容，软件负责格式、判分、展示和学习数据保护。

## 1. 文件及版本

UTF-8 JSON 对象，建议 `.json`；允许 UTF-8 BOM。根字段 `schemaVersion` 为字符串 `"1.2"`，旧文件 `"1.0"` 和 `"1.1"` 继续支持。不是备份文件，不含作答历史。以下 R=必填，O=可选，C=条件必填。未列字段允许保留，但软件不保证展示或解释，勿用于关键行为。

| 根字段 | 类型 | 规则 |
|---|---|---|
| schemaVersion | string | R，1.2 |
| bank | object | R |
| chapters | object[] | R，章节目录 |
| questions | object[] | R，题目数组 |
| knowledgePoints | object[] | O，知识点目录，默认空；引用时必填 |
| bGroups | object[] | C，有 B 型小题时必填，否则省略或空数组 |

## 2. bank（题库元数据）

| 字段 | 类型 | 规则 |
|---|---|---|
| id | string | R，稳定唯一，非空；新版内容不得更换现有ID |
| name | string | R，显示名，可更新 |
| version | string | R（1.1/1.2），题库版本，例如 3.0.0，独立于软件版本 |
| sourceFile | string | O，来源说明，默认空 |
| parsedAt / updatedAt | string | O，ISO 8601 UTC 时间；实际导入时间由软件记录 |
| textbook | object | O，教材定位，见教学信息 |
| compatibility | object | O，兼容声明，见下节 |
| stats | object | O，由程序重算；可保留 skipped 原因计数对象 |

旧版 `stats` 为 `{total,verified,pending,byType,skipped}`，均为非负计数（byType、skipped 为 string→number）。新版 verified/pending 表示可判分/隔离数量，而不是官方核实数。不要把软件统计当作教材核实凭证。

### compatibility

`minSoftwareVersion`、`fullSoftwareVersion` 均为可选的三段数字字符串（例如 `"2.0.7"`）；`requiredFeatures` 与 `optionalFeatures` 为字符串数组。软件 2.0.7 实际识别：`choice`、`structured_explanation`、`knowledge_tree`、`quality_isolation`、`incremental_update`、`bank_details`、`b_groups`。未知必需能力或最低版本高于当前软件 → 拒绝；未知可选能力或完整功能版本高于当前软件 → 基础兼容。否则完整兼容，意指声明的格式与能力兼容，不代表内容准确或真机通过。

Schema 1.0 旧软件只接受根 `schemaVersion:"1.0"`，不能直接把 1.1/1.2 文件改名使用。需要旧版兼容时，单独生成 1.0 基础版（同样保留 bank.id、题目 id），只包含可可靠判分的题，结构化解析写进普通 `explanation`，去除知识树及新增字段；不能让争议题进入旧软件普通练习。对于已升级到 1.1/1.2 的本机题库，新软件拒绝用更低 Schema 覆盖它，以防高级字段丢失。已有不含 B 型题的 Schema 1.1 题库可继续使用，不必整体重做；如需向旧软件分发 B 型题，应另导出拆分版，不可用于覆盖原题库。不要混用新旧版本进行增量更新。

## 3. chapters

| 字段 | 类型 | 规则 |
|---|---|---|
| id | string | R，题库内稳定唯一 |
| name | string | R，章节名称 |
| order | integer | O，排序，默认数组序号+1 |
| questionCount | integer | O，程序重算 |
| paragraphRange | [integer,integer] | O，旧版文档段落范围，默认 [0,0] |
| bankId | string | O，旧版兼容字段，程序按所属题库设置 |

子章节放入 question.subchapter；知识点多级关系另见下节，不将来源模块号作为知识点。不同题库相同章节ID由程序内部隔离，导出时可能出现作用域前缀。

## 4. questions

| 字段 | 类型 | 规则 |
|---|---|---|
| id | string | R，至少3字符，全库全局唯一；建议 bank.id + 固定题目编号 |
| chapterId | string | R，引用 chapters.id |
| type | string | R，single / multiple / truefalse / b |
| stem | string | R，非空 |
| options | object[] | R，普通题至少2个；每个 `{key,text}`，key 唯一，text 非空；B 型题推荐空数组（从配伍组读取共享选项） |
| bGroupId | string | C，仅 type=b 时必填，指向 bGroups.id |
| answer | string[] | O，正式判分答案；ready 时必填且有效；隔离题可空数组 |
| grading | object | O，推荐明确填写；见质量管理 |
| verification | object | O，答案核实来源；见质量管理 |
| bankId | string | O，缺省继承 bank.id；显式填写必须一致 |
| chapterName | string | O，程序根据 chapterId 规范化 |
| subchapter | string | O，子章节名称，保留元数据 |
| number | integer | O，原始题号，非负；默认数组序号+1 |
| occurrence | integer | O，正整数，默认1；同题号重复时区分 |
| explanation | string | O，普通文本回退，建议每题提供；若空可由 teaching 合成 |
| teaching | object | O，结构化教学信息 |
| tags | string[] | O，旧版知识标签，默认[]；不可混入题号、来源编号 |
| difficulty | integer / null | O，1–5或null；1最易，5最难 |
| knowledgePointIds | string[] | O，引用知识点ID，支持多值，不重复 |
| relatedQuestionIds | string[] | O，同一交付文件中的其他题目ID，当前保留元数据 |
| verified | boolean | O，旧版判分兼容字段；1.1/1.2 中由 grading.status 派生；未声明 grading 则 true→ready，其余→pending |
| verifyNote | string | O，旧版来源备注，默认空 |
| contentHash | string | O，旧版 SHA-1 内容哈希；程序按实际题干/选项重算 |
| source | object | O，来源元数据，见下节 |
| revision | integer | O，题目内容修订号，建议从1开始，内容更改递增（元数据） |
| revisionHistory | object[] | O，修订记录，建议 `{revision,at,summary}`（保留元数据） |
| createdAt / updatedAt | string | O，ISO 8601 时间，缺省继承题库时间 |

单选：A–E 中至少2项，ready 时 answer 恰好1个；多选：A–E 中至少2项，ready 时 answer 至少2个；判断：必须恰有 T/F 两个选项，ready 时 answer 恰好1个。键使用大写。答案不包含选项文字。多选答案顺序无关，判分按选项键集合。不要把单选答案写成字符串。Schema 1.2 暂未开放 F 及更多选择项、填空、简答、图片字段或富文本执行；需要这些功能时升级规范，不伪装成已支持题型。

source 可包含 `paragraphRange`（整数二元数组）、`answerParagraph`（整数或 null）、`rawAnswer`（string）、`rawBlock`（string）、`module`（string）、`originalNumber`（string 或整数）、`references`（string[]），默认前四项为 `[0,0]`、null、空字符串、空字符串。后面三项作为扩展元数据保留，不参与知识点统计。

## 4A. 原生 B 型配伍题（Schema 1.2 新增）

组内共享同一组选项，逐个小题作答、独立计分、独立保留错题记录。每个小题均保留独立 `question.id`，禁止把整组答案拼成一个字符串。

`bGroups` 每项为对象：

| 字段 | 类型 | 规则 |
|---|---|---|
| id | string | R，题库内稳定唯一，非空 |
| bankId | string | O，继承 bank.id；显式填写必须一致 |
| chapterId | string | R，组及所有组内题必须属同一章节 |
| sharedOptions | object[] | R，至少2个 `{key,text}`，A–E、唯一键、非空文本 |
| questionIds | string[] | R，至少2个，顺序即配伍组题干顺序；引用完整、无重复 |
| number | integer | O，原始组号（元数据） |
| source | object | O，原始组来源（元数据） |
| createdAt / updatedAt | string | O，来源时间（元数据） |

组内每道题 `type:"b"`、`bGroupId:"对应组ID"`、`options:[]`，`stem` 为当前小题题干，`answer` 为共享选项键数组；ready 时恰好一个键；隔离题可空。同一答案允许用于多个题干。若 `options` 非空，必须与共享选项完全一致；软件规范化时将共享选项填入运行副本并补齐 `bGroupIndex`、`bGroupSize`、`bGroupQuestionIds`，生产方无需编写这些派生字段。`teaching.options` 的键引用共享选项。内容哈希按**题干+共享选项**计算，修改共享选项会使对应历史题面需要重新评估。更新配伍题时需提供整组全部小题及同一稳定组ID，不得只提供半组或改变已有小题ID。组内待核/争议/停用小题仍隔离；其余可判分小题可参与正常复习。按小题数计算题量与分值；错题重练补齐同组可判分小题；分题型组卷要求完整可判分组满足指定小题数，无法匹配时提示修改题量。

兼容声明：有 B 型题应声明 `minSoftwareVersion:"2.0.7"`、`requiredFeatures:["choice","b_groups"]`（另按需加入其他能力）；软件也会根据组结构识别必需能力。旧同学版的 Schema 1.0 B 型扩展可由新版自动转换为 1.2。普通 1.0/1.1 文件仍可用。旧程序不支持新版配伍题结构。示例见附录D。

## 5. teaching

| 字段 | 类型 | 规则 |
|---|---|---|
| core | string | O，核心解析，直接展示 |
| options | object | O，选项 key→独立解释 string，必须引用实际选项键 |
| reasoning | string | O，机制链或计算过程 |
| confusions | string | O，易混淆知识点与辨析 |
| textbook | object | O，教材定位 |

textbook: `name` 为非空 string（对象存在时必填）；`edition`、`chapter`、`topic`、`pages` 均为可选 string。未核实的页码不填写。只有实际核对原文才可宣称教材核实，主题定位与正式核实分开。推荐同时提供完整的 `explanation` 回退文字；若没有该字段，程序把教学信息合成纯文本。

## 6. 知识点

`knowledgePoints` 每项 `{id: string, name: string, parentId?: string|null, relatedIds?: string[]}`。ID 题库内唯一；父节点、相关节点必须存在，父链不能循环。题目通过 `knowledgePointIds` 引用一个或多个实际考点，程序沿父链计算上级统计，同一题在同一父节点只计一次。不同知识点组可交叉，不应累加为总题数。旧 `tags` 在没有结构化知识点时用于回退归纳，过滤以“来源:”“原题:”“题号:”“source:”等开头的标签；Tutor 应彻底将来源字段与知识点拆开。相关题目和相关知识点关系已保留；独立关系图暂未实现。

## 7. 质量、可靠判分与来源

`grading.status` 必须取以下之一：

- `ready`：可以正常练习和正式判分，必须有合法 answer。
- `pending`：尚无可靠判分依据，默认隔离。
- `disputed`：存在歧义或争议，默认隔离。
- `retired`：过时、停用或废弃，默认隔离。

`grading.referenceAnswer` 是可选 string[]，仅为历史/参考答案，不参与判分。`grading.flags` 为可选 string[]，如 `disputed`、`suspected_error`、`unreliable`、`outdated`、`missing_context`。前三个不能与 ready 共存；不可靠、过时或缺条件题应选择 pending/disputed/retired；不要仅依赖 flags，状态才是判分开关。可附 `grading.note` 文本作为扩展说明。

`verification.kind` 必填（若 verification 存在）：`unreviewed`（未核）、`ai_independent`（AI独立解答）、`textbook`（核对教材）、`teacher`（教师答案）、`published_key`（原始公布答案）、`human_review`（人工复核）。`verification.sources` 是 string[]，后三类及 textbook 必须有可核查来源；AI可以提供依据但不能冒称教师/教材核实。可选 `verification.note` 为说明；可选 `verification.confidence` 作为非判分元数据，建议 low/medium/high。AI高置信答案可由 Tutor 明确设置 ready，但来源始终标示 AI。不能以置信度覆盖争议题状态。

## 8. 稳定ID、更新及哈希

升级既有题库时保持原 bank.id 不变（如 `example-bank-v1`），保留现有全部题目 ID（如 `example-bank-v1-ch01-q031`）。题号不是主键。改解析、答案、归类、难度、知识点不换ID；新增题分配从未使用的ID；废弃题标记 retired，不删除。推荐每次交付完整快照，包括原有题、全部章节/知识树和新题；当前导入器按ID增量合并，缺席题不删除。不要把局部知识树当完整快照；高级知识关系更新使用完整快照。候选版不提供自动内容版本回滚或差分补丁格式。导入先预览，事务失败回滚。答案、题型、题面或判分资格改变时标记历史记录 stale/needsReevaluation，不自动重写过去成绩；错次及收藏仍保留。含受影响题目的未完成会话需要先结束再更新。请不要选择跨ID重复冲突的“覆盖”来替代稳定ID更新。

contentHash 保持旧程序的 40位小写 SHA-1：题干及各选项文本 NFKC、移除空白、标点映射、小写；选项按key排序拼接 `KEY+标准化文本`，以 `|` 分隔，再用 `标准化题干||选项串` UTF-8 算SHA-1。答案不在哈希中，所以另比较正式答案。准确标点映射与算法以随附 JS 校验工具为准；不建议AI手算哈希，省略即可，软件补齐。哈希用于重复识别与题面变更，不是安全签名，也不能替代稳定ID。

## 9. 给 Tutor 的工作方式

1. 读取原题库 JSON，保留原ID、选项键及所有来源信息；按实际内容复核，拒绝捏造页码。
2. 根 schemaVersion 可保留 1.1（无B型），新增B型时改为 1.2，bank.version 改为 3.0.0；按第2节填写兼容声明。
3. 逐题给 teaching、verification、grading、knowledgePointIds；对争议题不强行判分。
4. 建立完整 knowledgePoints 目录，来源编号移到 source；普通 explanation 保留文字回退。
5. 将产出交给随附校验工具验证；软件内导入预览也执行同源校验。完整例子见 `Schema1.2-完整示例题库.json`（8个小题：单选、多选、判断、争议、待核及3个B型小题）。

命令：`node 题库校验工具.cjs 输入.json`（Node.js 18+）；可加第二个文件路径输出补齐字段及重算哈希后的 JSON：`node 题库校验工具.cjs 输入.json 输出.json`。原文件默认不改动。检查返回的 ok 和题数；工具不负责医学答案正确性或真机验收。普通用户直接在新版选择 JSON 导入即可，无需安装 Node。

## 10. 当前实施限制

2.0.7 候选实现了上述核心格式和B型配伍组、按题型分值、同学版备份转换、导入、隔离、结构化教学和知识树基础统计。关联题目/修订记录等明确列为保留元数据的字段暂不提供完整交互。完整功能声明只能包含实际支持的能力；软件版本仍是候选，不承诺所有平台通过。跨设备非覆盖备份合并、间隔复习完整实现、真机验收和真实V3.0联合测试仍属于后续交付范围。


## C. 附录：可直接运行的题库校验工具

```javascript
function gF(e){const t=new TextEncoder().encode(e),n=t.length,r=Math.floor(n*8/4294967296),i=n*8>>>0,a=Math.ceil((n+1+8)/64),o=new Uint8Array(a*64);o.set(t),o[n]=128;const s=new DataView(o.buffer);s.setUint32(a*64-8,r,!1),s.setUint32(a*64-4,i,!1);let l=1732584193,u=4023233417,c=2562383102,f=271733878,d=3285377520;const v=new Int32Array(80);for(let x=0;x<a;x++){const w=x*64;for(let j=0;j<16;j++)v[j]=s.getInt32(w+j*4,!1);for(let j=16;j<80;j++){const N=v[j-3]^v[j-8]^v[j-14]^v[j-16];v[j]=N<<1|N>>>31}let _=l,S=u,O=c,P=f,I=d;for(let j=0;j<80;j++){let N,T;j<20?(N=S&O|~S&P,T=1518500249):j<40?(N=S^O^P,T=1859775393):j<60?(N=S&O|S&P|O&P,T=2400959708):(N=S^O^P,T=3395469782);const M=(_<<5|_>>>27)+N+I+T+v[j]|0;I=P,P=O,O=S<<30|S>>>2,S=_,_=M}l=l+_|0,u=u+S|0,c=c+O|0,f=f+P|0,d=d+I|0}const y=x=>(x>>>0).toString(16).padStart(8,"0");return y(l)+y(u)+y(c)+y(f)+y(d)}const xF={"。":".","、":",","；":";","：":":","？":"?","！":"!","（":"(","）":")","“":'"',"”":'"',"‘":"'","’":"'","《":"<","》":">","【":"[","】":"]","·":".","—":"-","－":"-","～":"~","＊":"*","／":"/"};function tp(e){if(!e)return"";let t=e.normalize("NFKC");return t=t.replace(/[\s\u3000\u00a0]+/g,""),t=t.replace(/[。、；：？！（）“”‘’《》【】·—－～＊／]/g,n=>xF[n]??n),t.toLowerCase()}function bF(e){return[...e].sort((t,n)=>t.key.localeCompare(n.key)).map(t=>`${t.key.toUpperCase()}${tp(t.text)}`).join("|")}function Fb(e,t){const n=`${tp(e)}||${bF(t)}`;return gF(n)}
function q9Prepare(d){if(!d||typeof d!=="object"||!Array.isArray(d.questions))return d;const has=d.questions.some(q=>q?.type==="b"),groups=d.bGroups??[];if(!Array.isArray(groups))throw Error("bGroups 必须为数组");if(!has&&!groups.length){if(d.questions.some(q=>q?.bGroupId))throw Error("非 B 型题不可关联配伍组");return d}if(!["1.0","1.2"].includes(d.schemaVersion))throw Error("B 型题需要 Schema 1.2（或同学版 1.0 扩展）");const legacy=d.schemaVersion==="1.0";const byId=new Map(d.questions.map(q=>[q.id,q])),seen=new Set,covered=new Set;for(const g of groups){if(!g||typeof g.id!=="string"||!g.id.trim()||seen.has(g.id))throw Error("B 型组 ID 缺失或重复");seen.add(g.id);if((g.bankId??d.bank?.id)!==d.bank?.id||!Array.isArray(g.questionIds)||g.questionIds.length<2||new Set(g.questionIds).size!==g.questionIds.length||!Array.isArray(g.sharedOptions)||g.sharedOptions.length<2)throw Error("B 型组结构无效："+g.id);const keys=new Set;for(const o of g.sharedOptions){if(!o||!/^[A-E]$/.test(o.key)||typeof o.text!=="string"||!o.text.trim()||keys.has(o.key))throw Error("共享选项无效："+g.id);keys.add(o.key)}for(const [index,id] of g.questionIds.entries()){const q=byId.get(id);if(!q||q.type!=="b"||q.bGroupId!==g.id||q.chapterId!==g.chapterId||covered.has(id))throw Error("B 型组引用不一致："+id);covered.add(id);if(q.options?.length&&JSON.stringify(q.options)!==JSON.stringify(g.sharedOptions))throw Error("B 型题选项与共享组不一致："+id);if(q.answer!==undefined&&(!Array.isArray(q.answer)||q.answer.length>1||q.answer.some(k=>!keys.has(k))||q.verified===true&&q.answer.length!==1))throw Error("B 型题答案与共享选项不一致："+id);q.options=g.sharedOptions.map(o=>({...o}));q.bGroupIndex=index;q.bGroupSize=g.questionIds.length;q.bGroupQuestionIds=[...g.questionIds];if(index===0)q.bGroupMeta=Object.fromEntries(Object.entries(g).filter(([k])=>!["id","bankId","chapterId","sharedOptions","questionIds"].includes(k)))}}for(const q of d.questions)if(q.type==="b"&&!covered.has(q.id))throw Error("B 型题缺少有效共享组："+q.id);else if(q.type!=="b"&&q.bGroupId)throw Error("非 B 型题不能关联配伍组："+q.id);if(legacy){d.schemaVersion="1.2";d.bank.version=d.bank.version||"1.0.0";d.bank.compatibility={...(d.bank.compatibility||{}),minSoftwareVersion:"2.0.7",requiredFeatures:[...new Set([...(d.bank.compatibility?.requiredFeatures||[]),"b_groups"])]}}else{d.bank.compatibility={...(d.bank.compatibility||{}),requiredFeatures:[...new Set([...(d.bank.compatibility?.requiredFeatures||[]),"b_groups"])]}}return d}
const Q6_VERSION="2.0.7",Q6_FEATURES=["choice","structured_explanation","knowledge_tree","quality_isolation","incremental_update","bank_details","b_groups"];
function q6Compatibility(d){const c=d.bank?.compatibility||{},version=d.schemaVersion||"1.0",required=c.requiredFeatures||[],optional=c.optionalFeatures||[],cmp=(a,b)=>{const x=String(a).replace(/^v/i,"").split(".").map(Number),y=String(b).replace(/^v/i,"").split(".").map(Number);for(let i=0;i<Math.max(x.length,y.length);i++){const z=(x[i]||0)-(y[i]||0);if(z)return z}return 0};const missing=required.filter(f=>!Q6_FEATURES.includes(f)),partial=optional.filter(f=>!Q6_FEATURES.includes(f));if(!["1.0","1.1","1.2"].includes(version)||missing.length||cmp(Q6_VERSION,c.minSoftwareVersion||"0.0.0")<0)return {state:"incompatible",label:"不兼容",missing};if(partial.length||cmp(Q6_VERSION,c.fullSoftwareVersion||"0.0.0")<0)return {state:"basic",label:"基础兼容",missing:partial};return {state:"full",label:"完整兼容",missing:[]}}
function q6Ready(q){return q&&["single","multiple","truefalse","b"].includes(q.type)&&(q.type!=="b"||typeof q.bGroupId==="string"&&q.bGroupSize>=2&&Array.isArray(q.options)&&q.options.length>=2)&&q.verified===true&&Array.isArray(q.answer)&&q.answer.length>0&&(!q.grading||q.grading.status==="ready")}
function q6Tags(q){return [...new Set((q.tags||[]).filter(t=>typeof t==="string"&&!/^(?:来源|原题|原始题号|题号|source)\s*[:：]/i.test(t.trim())))];}
function q6Knowledge(q){return Array.isArray(q.knowledgePaths)&&q.knowledgePaths.length?q.knowledgePaths:q6Tags(q).map(x=>({id:"legacy:"+x,name:x,path:x}));}
function q6Normalize(input){const d=q9Prepare(JSON.parse(JSON.stringify(input)));const fail=(p,m)=>{throw Error(p+": "+m)},obj=(v,p)=>{if(!v||typeof v!=="object"||Array.isArray(v))fail(p,"应为对象");return v},str=(v,p)=>{if(typeof v!=="string"||!v.trim())fail(p,"应为非空字符串");return v},arr=(v,p)=>{if(!Array.isArray(v))fail(p,"应为数组");return v},strings=(v,p)=>arr(v,p).forEach((x,i)=>str(x,p+"["+i+"]")),unique=(items,p)=>{if(new Set(items).size!==items.length)fail(p,"存在重复值")};obj(d,"root");const v=d.schemaVersion;if(!["1.0","1.1","1.2"].includes(v))fail("schemaVersion","仅支持 1.0 / 1.1 / 1.2");const b=obj(d.bank,"bank"),id=str(b.id,"bank.id");str(b.name,"bank.name");if(v!=="1.0"){b.version=str(b.version,"bank.version");const c=b.compatibility||{};obj(c,"bank.compatibility");for(const k of ["minSoftwareVersion","fullSoftwareVersion"])if(c[k]!==undefined&&!/^\d+\.\d+\.\d+$/.test(c[k]))fail("bank.compatibility."+k,"应为 x.y.z");for(const k of ["requiredFeatures","optionalFeatures"])if(c[k]!==undefined)strings(c[k],k);if(b.textbook!==undefined){obj(b.textbook,"bank.textbook");str(b.textbook.name,"bank.textbook.name")}}
const compat=q6Compatibility(d);if(compat.state==="incompatible")fail("compatibility","需要升级软件或转换格式："+compat.missing.join(","));const now=b.updatedAt||b.parsedAt||"1970-01-01T00:00:00.000Z";b.sourceFile=b.sourceFile??"";b.parsedAt=b.parsedAt??now;
const cs=arr(d.chapters,"chapters"),qs=arr(d.questions,"questions");const cm=new Map;for(const [i,c] of cs.entries()){obj(c,"chapter");str(c.id,"chapter.id");str(c.name,"chapter.name");if(cm.has(c.id))fail("chapters","重复章节 ID "+c.id);cm.set(c.id,c);c.order=c.order??i+1;c.paragraphRange=c.paragraphRange??[0,0];if(!Number.isInteger(c.order)||!Array.isArray(c.paragraphRange)||c.paragraphRange.length!==2||c.paragraphRange.some(x=>!Number.isInteger(x)))fail("chapter","章节序号或段落范围无效");c.questionCount=0}const kp=arr(d.knowledgePoints??[],"knowledgePoints"),km=new Map;for(const k of kp){obj(k,"knowledgePoints[]");str(k.id,"knowledge.id");str(k.name,"knowledge.name");if(km.has(k.id))fail("knowledgePoints","重复 ID "+k.id);km.set(k.id,k)}function path(k,seen=new Set){if(seen.has(k.id))fail("knowledgePoints","父级循环 "+k.id);seen.add(k.id);if(k.parentId!=null&&!km.has(k.parentId))fail("knowledgePoints","父级不存在 "+k.parentId);return k.parentId?[...path(km.get(k.parentId),seen),k]:[k]}for(const k of kp){path(k);if(k.relatedIds!==undefined)strings(k.relatedIds,"relatedIds");for(const x of k.relatedIds||[])if(!km.has(x))fail("knowledgePoints","相关知识点不存在 "+x)}const qids=new Set,types={};let ready=0;for(const [i,q] of qs.entries()){const p="questions["+i+"]";obj(q,p);str(q.id,p+".id");if(q.id.length<3||qids.has(q.id))fail(p+".id","至少三字符且不可重复");qids.add(q.id);q.bankId=q.bankId??id;if(q.bankId!==id)fail(p,"bankId 不符");const ch=cm.get(q.chapterId);if(!ch)fail(p,"章节不存在");q.chapterName=ch.name;ch.questionCount++;if(!["single","multiple","truefalse","b"].includes(q.type))fail(p+".type","未知题型");str(q.stem,p+".stem");arr(q.options,p+".options");if(q.options.length<2)fail(p,"至少两个选项");for(const o of q.options){obj(o,p+".options");if(!/^[A-E]$|^[TF]$/.test(o.key)||typeof o.text!=="string"||(v!=="1.0"&&!o.text.trim()))fail(p,"选项无效")}const keys=q.options.map(o=>o.key);unique(keys,p+".options");if(q.type==="truefalse"&&(keys.length!==2||!keys.includes("T")||!keys.includes("F")))fail(p,"判断题必须有 T/F");if(q.type!=="truefalse"&&keys.some(k=>!/[A-E]/.test(k)))fail(p,"选择题使用 A-E");q.answer=q.answer??[];arr(q.answer,p+".answer");unique(q.answer,p+".answer");if(q.answer.some(x=>!keys.includes(x))||(q.type!=="multiple"&&q.answer.length>1)||(q.type==="multiple"&&q.answer.length===1))fail(p,"答案与题型或选项不符");q.number=q.number??i+1;q.occurrence=q.occurrence??1;if(!Number.isInteger(q.number)||q.number<0||!Number.isInteger(q.occurrence)||q.occurrence<1)fail(p,"题号或重复序号无效");q.tags=q.tags??[];strings(q.tags,p+".tags");q.difficulty=q.difficulty??null;if(q.difficulty!==null&&![1,2,3,4,5].includes(q.difficulty))fail(p,"difficulty 应为 1–5 或 null");q.verifyNote=q.verifyNote??"";q.verified=q.verified??false;if(typeof q.verified!=="boolean")fail(p,"verified 必须布尔值");q.createdAt=q.createdAt??now;q.updatedAt=q.updatedAt??now;q.source={paragraphRange:[0,0],answerParagraph:null,rawAnswer:"",rawBlock:"",...(q.source||{})};q.explanation=q.explanation??"";if(typeof q.explanation!=="string"||typeof q.verifyNote!=="string"||typeof q.createdAt!=="string"||typeof q.updatedAt!=="string")fail(p,"文本字段类型错误");if(!Array.isArray(q.source.paragraphRange)||q.source.paragraphRange.length!==2||q.source.paragraphRange.some(x=>!Number.isInteger(x))||q.source.answerParagraph!==null&&!Number.isInteger(q.source.answerParagraph)||typeof q.source.rawAnswer!=="string"||typeof q.source.rawBlock!=="string")fail(p,"source 元数据格式错误");q.contentHash=Fb(q.stem,q.options);if(v!=="1.0"){const g=q.grading??{status:q.verified?"ready":"pending"};obj(g,p+".grading");if(!["ready","pending","disputed","retired"].includes(g.status))fail(p,"grading.status 无效");if(g.referenceAnswer!==undefined){arr(g.referenceAnswer,p+".referenceAnswer");unique(g.referenceAnswer,p+".referenceAnswer");if(g.referenceAnswer.some(a=>!keys.includes(a)))fail(p,"参考答案不存在于选项")}if(g.flags!==undefined){strings(g.flags,p+".flags");if(g.status==="ready"&&g.flags.some(f=>["disputed","suspected_error","unreliable"].includes(f)))fail(p,"争议或不可靠题不能 ready")}if(g.status==="ready"&&!q.answer.length)fail(p,"ready 必须有判分答案");q.grading=g;q.verified=g.status==="ready";if(q.verification!==undefined){const a=obj(q.verification,p+".verification");if(!["unreviewed","ai_independent","textbook","teacher","published_key","human_review"].includes(a.kind))fail(p,"verification.kind 无效");if(a.sources!==undefined)strings(a.sources,p+".verification.sources");if(["textbook","teacher","published_key","human_review"].includes(a.kind)&&!a.sources?.length)fail(p,"核实来源不能为空")}const t=q.teaching;if(t!==undefined){obj(t,p+".teaching");for(const k of ["core","reasoning","confusions"])if(t[k]!==undefined&&typeof t[k]!=="string")fail(p,"teaching."+k+" 应为字符串");if(t.options!==undefined){obj(t.options,p+".teaching.options");for(const [k,x] of Object.entries(t.options))if(!keys.includes(k)||typeof x!=="string")fail(p,"逐选项解析键或内容无效")}if(t.textbook!==undefined){obj(t.textbook,p+".teaching.textbook");str(t.textbook.name,p+".teaching.textbook.name");for(const k of ["edition","chapter","topic","pages"])if(t.textbook[k]!==undefined&&typeof t.textbook[k]!=="string")fail(p,"教材定位应为字符串")}if(!q.explanation)q.explanation=[t.core,t.options&&"【逐选项解析】\n"+Object.entries(t.options).map(([k,x])=>k+". "+x).join("\n"),t.reasoning,t.confusions,t.textbook&&Object.values(t.textbook).join(" · ")].filter(Boolean).join("\n")}const ids=q.knowledgePointIds??[];strings(ids,p+".knowledgePointIds");unique(ids,p+".knowledgePointIds");const paths=new Map;for(const k of ids){if(!km.has(k))fail(p,"知识点不存在 "+k);const a=path(km.get(k));a.forEach((x,j)=>paths.set(x.id,{id:x.id,name:x.name,path:a.slice(0,j+1).map(v=>v.name).join(" / ")}))}q.knowledgePaths=[...paths.values()];if(q.relatedQuestionIds!==undefined)strings(q.relatedQuestionIds,p+".relatedQuestionIds");}else if(q.verified&&!q.answer.length)fail(p,"已核但答案为空");if(q6Ready(q))ready++;types[q.type]=(types[q.type]||0)+1}for(const q of qs)for(const x of q.relatedQuestionIds||[])if(!qids.has(x))fail(q.id,"相关题目不存在 "+x);b.stats={total:qs.length,verified:ready,pending:qs.length-ready,byType:types,skipped:b.stats?.skipped||{}};return d}

const fs=require("fs");if(require.main===module){try{const input=JSON.parse(fs.readFileSync(process.argv[2],"utf8").replace(/^\uFEFF/,""));const d=q6Normalize(input);console.log(JSON.stringify({ok:true,bank:d.bank.id,schema:d.schemaVersion,stats:d.bank.stats,compatibility:q6Compatibility(d)},null,2));if(process.argv[3])fs.writeFileSync(process.argv[3],JSON.stringify(d,null,2));}catch(e){console.error(e.message);process.exitCode=1}}module.exports={q6Normalize,q6Ready,q6Compatibility,Fb,q6Knowledge};
```

## D. 附录：完整JSON示例题库

```json
{
  "schemaVersion": "1.2",
  "bank": {
    "id": "schema11-demo",
    "name": "Schema 1.2 格式演示（非正式学习题库）",
    "version": "1.1.0",
    "sourceFile": "原创格式示例",
    "updatedAt": "2026-12-14T00:00:00Z",
    "textbook": {
      "name": "无（原创示例）"
    },
    "compatibility": {
      "minSoftwareVersion": "2.0.7",
      "fullSoftwareVersion": "2.0.7",
      "requiredFeatures": [
        "choice",
        "quality_isolation",
        "b_groups"
      ],
      "optionalFeatures": [
        "structured_explanation",
        "knowledge_tree",
        "bank_details",
        "incremental_update"
      ]
    },
    "parsedAt": "2026-12-14T00:00:00Z",
    "stats": {
      "total": 8,
      "verified": 6,
      "pending": 2,
      "byType": {
        "single": 2,
        "multiple": 1,
        "truefalse": 2,
        "b": 3
      },
      "skipped": {}
    }
  },
  "chapters": [
    {
      "id": "demo-basics",
      "name": "基础数学",
      "order": 1,
      "paragraphRange": [
        0,
        0
      ],
      "questionCount": 8
    }
  ],
  "knowledgePoints": [
    {
      "id": "math",
      "name": "数学基础"
    },
    {
      "id": "math.arithmetic",
      "name": "四则运算",
      "parentId": "math"
    },
    {
      "id": "math.add",
      "name": "加法",
      "parentId": "math.arithmetic",
      "relatedIds": [
        "math.multiply"
      ]
    },
    {
      "id": "math.multiply",
      "name": "乘法",
      "parentId": "math.arithmetic",
      "relatedIds": [
        "math.add"
      ]
    }
  ],
  "questions": [
    {
      "id": "schema11-demo-q001",
      "chapterId": "demo-basics",
      "type": "single",
      "number": 1,
      "stem": "2 + 3 等于多少？",
      "options": [
        {
          "key": "A",
          "text": "4"
        },
        {
          "key": "B",
          "text": "5"
        },
        {
          "key": "C",
          "text": "6"
        }
      ],
      "answer": [
        "B"
      ],
      "grading": {
        "status": "ready"
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创示例计算，非教材或教师答案"
        ]
      },
      "knowledgePointIds": [
        "math.add"
      ],
      "difficulty": 1,
      "teaching": {
        "core": "2 加 3 等于 5。",
        "options": {
          "A": "错误，少算了1。",
          "B": "正确。",
          "C": "错误，多算了1。"
        },
        "reasoning": "从2开始向上计数3次：3、4、5。",
        "confusions": "注意加法与乘法不同。",
        "textbook": {
          "name": "无（原创示例）",
          "chapter": "四则运算",
          "topic": "整数加法"
        }
      },
      "relatedQuestionIds": [
        "schema11-demo-q002"
      ],
      "revision": 1,
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "verifyNote": "",
      "verified": true,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "2 加 3 等于 5。\n【逐选项解析】\nA. 错误，少算了1。\nB. 正确。\nC. 错误，多算了1。\n从2开始向上计数3次：3、4、5。\n注意加法与乘法不同。\n无（原创示例） · 四则运算 · 整数加法",
      "contentHash": "4c1a09586a0de541d09a6518186c92a3bf6068a9",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        },
        {
          "id": "math.arithmetic",
          "name": "四则运算",
          "path": "数学基础 / 四则运算"
        },
        {
          "id": "math.add",
          "name": "加法",
          "path": "数学基础 / 四则运算 / 加法"
        }
      ]
    },
    {
      "id": "schema11-demo-q002",
      "chapterId": "demo-basics",
      "type": "multiple",
      "number": 2,
      "stem": "哪些算式结果等于6？",
      "options": [
        {
          "key": "A",
          "text": "2×3"
        },
        {
          "key": "B",
          "text": "3+3"
        },
        {
          "key": "C",
          "text": "2+3"
        },
        {
          "key": "D",
          "text": "3×3"
        }
      ],
      "answer": [
        "A",
        "B"
      ],
      "grading": {
        "status": "ready"
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创示例计算，非教材或教师答案"
        ]
      },
      "knowledgePointIds": [
        "math.add",
        "math.multiply"
      ],
      "teaching": {
        "core": "A、B均等于6。",
        "options": {
          "A": "正确，2乘3为6。",
          "B": "正确，3加3为6。",
          "C": "错误，等于5。",
          "D": "错误，等于9。"
        }
      },
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "difficulty": null,
      "verifyNote": "",
      "verified": true,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "A、B均等于6。\n【逐选项解析】\nA. 正确，2乘3为6。\nB. 正确，3加3为6。\nC. 错误，等于5。\nD. 错误，等于9。",
      "contentHash": "4bb2a8ae95a77259061ff991515dff4383f8a6d1",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        },
        {
          "id": "math.arithmetic",
          "name": "四则运算",
          "path": "数学基础 / 四则运算"
        },
        {
          "id": "math.add",
          "name": "加法",
          "path": "数学基础 / 四则运算 / 加法"
        },
        {
          "id": "math.multiply",
          "name": "乘法",
          "path": "数学基础 / 四则运算 / 乘法"
        }
      ]
    },
    {
      "id": "schema11-demo-q003",
      "chapterId": "demo-basics",
      "type": "truefalse",
      "number": 3,
      "stem": "3×4=12。",
      "options": [
        {
          "key": "T",
          "text": "正确"
        },
        {
          "key": "F",
          "text": "错误"
        }
      ],
      "answer": [
        "T"
      ],
      "grading": {
        "status": "ready"
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创示例计算，非教材或教师答案"
        ]
      },
      "knowledgePointIds": [
        "math.multiply"
      ],
      "teaching": {
        "core": "3个4相加为12。"
      },
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "difficulty": null,
      "verifyNote": "",
      "verified": true,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "3个4相加为12。",
      "contentHash": "58f7bcefe3d0848327a3d9de75e87d4ad7f62994",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        },
        {
          "id": "math.arithmetic",
          "name": "四则运算",
          "path": "数学基础 / 四则运算"
        },
        {
          "id": "math.multiply",
          "name": "乘法",
          "path": "数学基础 / 四则运算 / 乘法"
        }
      ]
    },
    {
      "id": "schema11-demo-q004",
      "chapterId": "demo-basics",
      "type": "single",
      "number": 4,
      "stem": "此题缺失必要条件，x等于多少？",
      "options": [
        {
          "key": "A",
          "text": "1"
        },
        {
          "key": "B",
          "text": "2"
        }
      ],
      "answer": [],
      "grading": {
        "status": "disputed",
        "referenceAnswer": [
          "A"
        ],
        "flags": [
          "disputed"
        ]
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创示例计算，非教材或教师答案"
        ]
      },
      "knowledgePointIds": [
        "math"
      ],
      "teaching": {
        "core": "题干未给出任何约束，不能判分。"
      },
      "revision": 1,
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "difficulty": null,
      "verifyNote": "",
      "verified": false,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "题干未给出任何约束，不能判分。",
      "contentHash": "964a08dc5a2de38db867deda9db6dc5fe732b477",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        }
      ]
    },
    {
      "id": "schema11-demo-q005",
      "chapterId": "demo-basics",
      "type": "truefalse",
      "number": 5,
      "stem": "未给出完整命题。",
      "options": [
        {
          "key": "T",
          "text": "正确"
        },
        {
          "key": "F",
          "text": "错误"
        }
      ],
      "answer": [],
      "grading": {
        "status": "pending"
      },
      "verification": {
        "kind": "unreviewed"
      },
      "knowledgePointIds": [
        "math"
      ],
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "difficulty": null,
      "verifyNote": "",
      "verified": false,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "",
      "contentHash": "cdb1933be21c5f3bfc17a491aa36827ff6d69fab",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        }
      ]
    },
    {
      "id": "schema11-demo-q006",
      "chapterId": "demo-basics",
      "type": "b",
      "bGroupId": "schema12-demo-b001",
      "number": 6,
      "stem": "1 + 2 等于多少？",
      "options": [],
      "answer": [
        "A"
      ],
      "grading": {
        "status": "ready"
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创计算示例"
        ]
      },
      "teaching": {
        "core": "1 加 2 等于 3。",
        "options": {
          "A": "正确。",
          "B": "错误，与计算结果不同。",
          "C": "错误，与计算结果不同。",
          "D": "错误，与计算结果不同。"
        }
      },
      "knowledgePointIds": [
        "math.add"
      ],
      "difficulty": 1,
      "revision": 1,
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "verifyNote": "",
      "verified": true,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "1 加 2 等于 3。\n【逐选项解析】\nA. 正确。\nB. 错误，与计算结果不同。\nC. 错误，与计算结果不同。\nD. 错误，与计算结果不同。",
      "contentHash": "42440d9b70aa8f47ef53f1b07e5add9faf3d8c90",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        },
        {
          "id": "math.arithmetic",
          "name": "四则运算",
          "path": "数学基础 / 四则运算"
        },
        {
          "id": "math.add",
          "name": "加法",
          "path": "数学基础 / 四则运算 / 加法"
        }
      ]
    },
    {
      "id": "schema11-demo-q007",
      "chapterId": "demo-basics",
      "type": "b",
      "bGroupId": "schema12-demo-b001",
      "number": 7,
      "stem": "2 + 2 等于多少？",
      "options": [],
      "answer": [
        "B"
      ],
      "grading": {
        "status": "ready"
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创计算示例"
        ]
      },
      "teaching": {
        "core": "2 加 2 等于 4。",
        "options": {
          "A": "错误，与计算结果不同。",
          "B": "正确。",
          "C": "错误，与计算结果不同。",
          "D": "错误，与计算结果不同。"
        }
      },
      "knowledgePointIds": [
        "math.add"
      ],
      "difficulty": 1,
      "revision": 1,
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "verifyNote": "",
      "verified": true,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "2 加 2 等于 4。\n【逐选项解析】\nA. 错误，与计算结果不同。\nB. 正确。\nC. 错误，与计算结果不同。\nD. 错误，与计算结果不同。",
      "contentHash": "79a2fd3e0c6947e2f6e216d79588836549e5d9ea",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        },
        {
          "id": "math.arithmetic",
          "name": "四则运算",
          "path": "数学基础 / 四则运算"
        },
        {
          "id": "math.add",
          "name": "加法",
          "path": "数学基础 / 四则运算 / 加法"
        }
      ]
    },
    {
      "id": "schema11-demo-q008",
      "chapterId": "demo-basics",
      "type": "b",
      "bGroupId": "schema12-demo-b001",
      "number": 8,
      "stem": "3 + 3 等于多少？",
      "options": [],
      "answer": [
        "D"
      ],
      "grading": {
        "status": "ready"
      },
      "verification": {
        "kind": "ai_independent",
        "sources": [
          "原创计算示例"
        ]
      },
      "teaching": {
        "core": "3 加 3 等于 6。",
        "options": {
          "A": "错误，与计算结果不同。",
          "B": "错误，与计算结果不同。",
          "C": "错误，与计算结果不同。",
          "D": "正确。"
        }
      },
      "knowledgePointIds": [
        "math.add"
      ],
      "difficulty": 1,
      "revision": 1,
      "bankId": "schema11-demo",
      "chapterName": "基础数学",
      "occurrence": 1,
      "tags": [],
      "verifyNote": "",
      "verified": true,
      "createdAt": "2026-12-14T00:00:00Z",
      "updatedAt": "2026-12-14T00:00:00Z",
      "source": {
        "paragraphRange": [
          0,
          0
        ],
        "answerParagraph": null,
        "rawAnswer": "",
        "rawBlock": ""
      },
      "explanation": "3 加 3 等于 6。\n【逐选项解析】\nA. 错误，与计算结果不同。\nB. 错误，与计算结果不同。\nC. 错误，与计算结果不同。\nD. 正确。",
      "contentHash": "419a76ba3392f355d32e39214c78506918ed32e7",
      "knowledgePaths": [
        {
          "id": "math",
          "name": "数学基础",
          "path": "数学基础"
        },
        {
          "id": "math.arithmetic",
          "name": "四则运算",
          "path": "数学基础 / 四则运算"
        },
        {
          "id": "math.add",
          "name": "加法",
          "path": "数学基础 / 四则运算 / 加法"
        }
      ]
    }
  ],
  "bGroups": [
    {
      "id": "schema12-demo-b001",
      "bankId": "schema11-demo",
      "chapterId": "demo-basics",
      "sharedOptions": [
        {
          "key": "A",
          "text": "3"
        },
        {
          "key": "B",
          "text": "4"
        },
        {
          "key": "C",
          "text": "5"
        },
        {
          "key": "D",
          "text": "6"
        }
      ],
      "questionIds": [
        "schema11-demo-q006",
        "schema11-demo-q007",
        "schema11-demo-q008"
      ],
      "number": 1
    }
  ]
}
```
