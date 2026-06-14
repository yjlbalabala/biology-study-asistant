# Web application requirements for biology-study-assistant
_Exported on 6/14/2026 at 15:04:02 GMT+8 from Cursor (3.6.31)_

---

**User**

## 需求分析

该网页主要用于高中生学习生物课程使用，核心需求不限于：

1、学生可以通过图片上传自己的作业（如课题本、试卷等等），该网页可以对学生上传的作业进行批改。

2、根据批改结果进行精准分析。对于错题，要有正确答案和详细的解题思路和解题步骤（优化：这里最好针对不同的题型进行说明）。

3、给每个学生进行个性化分析与类型题目和其对应的知识点推荐。做对的题目和做错的题目进行二八开推荐，推荐的题目量不能太多也不能太少（3-5题）。若一次作业中一个学生的正确率比较高，甚至没有错误，则对学生进行鼓励，同时也不能让该学生松懈，若题目中有高考比较重要的考点，仍然要着重强调让学生重视。若一次作业中一个学生的错误率比较高，同样对该同学进行鼓励，不仅要给出每道题的正确答案和详细的解题思路和解题步骤（参考第二点），还要略微降低推荐例题的难度，根据学生以往的答题情况来出题。

4、 管理员（教师）要有学生管理、作业管理、学生的作业历史记录管理、分析记录管理（包含学生的答题情况和分析情况）。

// 功能可以根据核心需求进行完善

--------------
请你帮我生成 mermaid 语法的核心业务流程图，帮我更好的理解需求

---

**Cursor**

根据你的需求，我整理了几张 **Mermaid 核心业务流程图**，覆盖学生端、批改分析、个性化推荐和管理员端。

---

## 1. 系统角色与总体业务概览

```mermaid
flowchart TB
    subgraph 角色
        S[学生]
        T[管理员/教师]
    end

    subgraph 学生端核心流程
        A1[上传作业图片] --> A2[OCR识别与题目解析]
        A2 --> A3[自动批改]
        A3 --> A4[错题分析与解题讲解]
        A4 --> A5[个性化知识点分析]
        A5 --> A6[智能题目推荐 3-5题]
        A6 --> A7[查看历史记录]
    end

    subgraph 教师端核心流程
        B1[学生管理] --> B2[作业管理]
        B2 --> B3[查看学生作业历史]
        B3 --> B4[查看分析记录]
        B4 --> B5[答题情况统计]
    end

    S --> A1
    T --> B1

    A3 -.->|数据同步| B3
    A5 -.->|分析结果| B4
```

---

## 2. 学生作业上传与批改流程（核心）

```mermaid
flowchart TD
    Start([学生进入系统]) --> Upload[上传作业图片<br/>课题本/试卷等]
    Upload --> Validate{图片是否有效?}
    Validate -->|否| UploadFail[提示重新上传]
    UploadFail --> Upload
    Validate -->|是| OCR[OCR识别文字与题目结构]
    OCR --> Parse[题目解析<br/>识别题型/题号/作答内容]
    Parse --> Match[与标准答案/知识点库匹配]
    Match --> Grade[自动批改<br/>标记对/错/部分正确]
    Grade --> Save[保存批改结果]
    Save --> Branch{是否存在错题?}

    Branch -->|有错题| WrongFlow[进入错题分析流程]
    Branch -->|全对或高正确率| RightFlow[进入鼓励+考点强调流程]

    WrongFlow --> Analysis[精准分析模块]
    RightFlow --> Analysis

    Analysis --> Recommend[个性化推荐模块]
    Recommend --> End([展示完整报告])
```

---

## 3. 批改结果分析与错题讲解流程

```mermaid
flowchart TD
    Input[批改结果输入] --> Stats[统计正确率<br/>各题型得分情况]
    Stats --> Classify[按题型分类<br/>选择/填空/简答/实验等]

    Classify --> WrongQ{错题列表}
    WrongQ -->|每道错题| Detail[生成错题报告]

    Detail --> D1[给出正确答案]
    Detail --> D2[详细解题思路]
    Detail --> D3[分步骤解题过程]
    Detail --> D4[按题型定制讲解模板]

    D1 & D2 & D3 & D4 --> Knowledge[关联知识点标签]
    Knowledge --> WeakPoint[识别薄弱知识点]
    WeakPoint --> Profile[更新学生知识画像]
```

---

## 4. 个性化分析与题目推荐流程（二八开 + 3~5题）

```mermaid
flowchart TD
    Start([分析完成]) --> Rate{学生本次正确率?}

    Rate -->|高正确率 ≥80%<br/>甚至全对| High[高正确率分支]
    Rate -->|低正确率 <80%| Low[低正确率分支]

    High --> H1[给予鼓励性反馈]
    H1 --> H2{是否含高考重点考点?}
    H2 -->|是| H3[着重强调该考点<br/>提醒不可松懈]
    H2 -->|否| H4[适度拓展练习]
    H3 --> RecHigh[推荐 3-5 题<br/>偏巩固+拔高]
    H4 --> RecHigh

    Low --> L1[给予鼓励性反馈<br/>降低挫败感]
    L1 --> L2[每道错题完整讲解<br/>答案+思路+步骤]
    L2 --> L3[查询学生历史答题记录]
    L3 --> L4[评估当前能力水平]
    L4 --> RecLow[推荐 3-5 题<br/>难度略降<br/>针对薄弱知识点]

    RecHigh --> Mix[二八开配比策略]
    RecLow --> Mix

    Mix --> M1[约 80% 来自错题相关<br/>题型/知识点]
    Mix --> M2[约 20% 来自做对题目的<br/>巩固/拓展]
    M1 & M2 --> Final[最终输出 3-5 道推荐题]
    Final --> End([展示个性化学习报告])
```

---

## 5. 教师/管理员管理流程

```mermaid
flowchart LR
    Admin([教师登录]) --> SM[学生管理]

    SM --> SM1[新增/编辑/删除学生]
    SM --> SM2[查看学生基本信息]
    SM --> SM3[查看学生知识画像]

    Admin --> HM[作业管理]
    HM --> HM1[创建/发布作业任务]
    HM --> HM2[设置标准答案与知识点]
    HM --> HM3[查看全班提交情况]

    Admin --> HH[作业历史记录]
    HH --> HH1[按学生查看历次作业]
    HH --> HH2[按时间/作业筛选]
    HH --> HH3[查看原始图片与批改结果]

    Admin --> AR[分析记录管理]
    AR --> AR1[学生答题情况统计]
    AR --> AR2[错题分布与薄弱点]
    AR --> AR3[推荐题目记录]
    AR --> AR4[正确率趋势分析]
```

---

## 6. 端到端完整业务时序（学生一次作业闭环）

```mermaid
sequenceDiagram
    actor 学生
    participant 前端
    participant 批改服务
    participant 分析引擎
    participant 推荐引擎
    participant 数据库
    actor 教师

    学生->>前端: 上传作业图片
    前端->>批改服务: 提交图片
    批改服务->>批改服务: OCR + 题目解析 + 批改
    批改服务->>数据库: 保存批改结果
    批改服务->>分析引擎: 触发分析

    分析引擎->>分析引擎: 统计正确率、识别薄弱点
    分析引擎->>分析引擎: 生成错题讲解（分题型）
    分析引擎->>推荐引擎: 请求个性化推荐

    推荐引擎->>数据库: 查询学生历史记录
    推荐引擎->>推荐引擎: 二八开选题 + 难度调整
    推荐引擎->>数据库: 保存推荐记录

    分析引擎->>前端: 返回完整分析报告
    前端->>学生: 展示结果（讲解+推荐题+鼓励语）

    教师->>前端: 查看学生管理/历史/分析
    前端->>数据库: 查询相关记录
    数据库->>前端: 返回数据
    前端->>教师: 展示统计与详情
```

---

## 流程要点小结

| 模块 | 核心逻辑 |
|------|----------|
| **批改** | 图片 → OCR → 题目解析 → 自动判分 |
| **错题讲解** | 按题型输出：正确答案 + 思路 + 分步过程 |
| **推荐策略** | 3~5 题；错题相关约 80%，做对题目巩固约 20% |
| **高正确率** | 鼓励 + 高考重点考点提醒 + 适度拔高 |
| **低正确率** | 鼓励 + 完整讲解 + 参考历史降难度出题 |
| **教师端** | 学生 / 作业 / 历史 / 分析 四类管理 |

---

如果你需要，我还可以继续补充：
- **数据库 ER 图**（学生、作业、批改、分析、推荐等实体关系）
- **系统架构图**（前端 / 后端 / AI 模块分层）
- **状态机图**（作业状态：待提交 → 批改中 → 已分析 → 已完成）

---

**User**

需要，请你继续补充

---

**Cursor**

继续补充 **数据库 ER 图**、**系统架构图** 和 **作业状态机图**，并加上 **知识点与推荐引擎** 相关设计，方便你从数据到流程整体理解系统。

---

## 7. 数据库 ER 图（实体关系）

```mermaid
erDiagram
    USER ||--o{ STUDENT : "角色为student"
    USER ||--o{ TEACHER : "角色为teacher"
    
    TEACHER ||--o{ CLASS : manages
    CLASS ||--o{ STUDENT : contains
    
    TEACHER ||--o{ ASSIGNMENT : creates
    CLASS ||--o{ ASSIGNMENT : "assigned_to"
    
    ASSIGNMENT ||--o{ ASSIGNMENT_QUESTION : contains
    QUESTION_BANK ||--o{ ASSIGNMENT_QUESTION : references
    KNOWLEDGE_POINT ||--o{ QUESTION_BANK : tags
    
    STUDENT ||--o{ SUBMISSION : submits
    ASSIGNMENT ||--o{ SUBMISSION : receives
    
    SUBMISSION ||--|| SUBMISSION_IMAGE : has
    SUBMISSION ||--o{ ANSWER_RECORD : generates
    
    ASSIGNMENT_QUESTION ||--o{ ANSWER_RECORD : "student_answer_for"
    ANSWER_RECORD ||--o| WRONG_ANSWER_ANALYSIS : "if_wrong"
    
    SUBMISSION ||--|| ANALYSIS_REPORT : produces
    ANALYSIS_REPORT ||--o{ WEAK_KNOWLEDGE : identifies
    KNOWLEDGE_POINT ||--o{ WEAK_KNOWLEDGE : references
    
    ANALYSIS_REPORT ||--o{ RECOMMENDATION : generates
    RECOMMENDATION ||--o{ RECOMMENDED_QUESTION : contains
    QUESTION_BANK ||--o{ RECOMMENDED_QUESTION : references
    
    STUDENT ||--|| STUDENT_PROFILE : has
    STUDENT_PROFILE ||--o{ KNOWLEDGE_MASTERY : tracks
    KNOWLEDGE_POINT ||--o{ KNOWLEDGE_MASTERY : measured_by

    USER {
        bigint id PK
        string username
        string password_hash
        enum role "student|teacher|admin"
        datetime created_at
    }

    STUDENT {
        bigint id PK
        bigint user_id FK
        bigint class_id FK
        string name
        string grade "高一|高二|高三"
        datetime enrolled_at
    }

    TEACHER {
        bigint id PK
        bigint user_id FK
        string name
        string subject "生物"
    }

    CLASS {
        bigint id PK
        bigint teacher_id FK
        string name
        string grade
    }

    ASSIGNMENT {
        bigint id PK
        bigint teacher_id FK
        bigint class_id FK
        string title
        enum type "课题本|试卷|练习"
        datetime deadline
        enum status "draft|published|closed"
    }

    QUESTION_BANK {
        bigint id PK
        enum question_type "选择|填空|简答|实验"
        text content
        text standard_answer
        enum difficulty "easy|medium|hard"
        enum exam_importance "normal|gaokao_key"
        bigint knowledge_point_id FK
    }

    ASSIGNMENT_QUESTION {
        bigint id PK
        bigint assignment_id FK
        bigint question_id FK
        int sort_order
        decimal score
    }

    KNOWLEDGE_POINT {
        bigint id PK
        string name
        string chapter "如：细胞呼吸"
        enum level "基础|重点|高考高频"
        bigint parent_id FK
    }

    SUBMISSION {
        bigint id PK
        bigint student_id FK
        bigint assignment_id FK
        enum status "pending|ocr_processing|grading|analyzing|completed|failed"
        decimal accuracy_rate
        datetime submitted_at
        datetime completed_at
    }

    SUBMISSION_IMAGE {
        bigint id PK
        bigint submission_id FK
        string image_url
        int page_order
    }

    ANSWER_RECORD {
        bigint id PK
        bigint submission_id FK
        bigint assignment_question_id FK
        enum result "correct|wrong|partial"
        text student_answer_raw
        text student_answer_parsed
        decimal score_obtained
    }

    WRONG_ANSWER_ANALYSIS {
        bigint id PK
        bigint answer_record_id FK
        text correct_answer
        text solution_idea
        text solution_steps
        enum question_type "选择|填空|简答|实验"
    }

    ANALYSIS_REPORT {
        bigint id PK
        bigint submission_id FK
        enum performance_level "high|medium|low"
        text encouragement_message
        text gaokao_key_reminder
        text summary
        datetime created_at
    }

    WEAK_KNOWLEDGE {
        bigint id PK
        bigint analysis_report_id FK
        bigint knowledge_point_id FK
        decimal mastery_score
    }

    RECOMMENDATION {
        bigint id PK
        bigint analysis_report_id FK
        int total_count "3-5"
        enum strategy "consolidate|remedial|mixed"
    }

    RECOMMENDED_QUESTION {
        bigint id PK
        bigint recommendation_id FK
        bigint question_id FK
        enum source_type "wrong_related|correct_related"
        decimal weight "0.8或0.2"
        enum difficulty_adjusted "down|same|up"
    }

    STUDENT_PROFILE {
        bigint id PK
        bigint student_id FK
        decimal overall_accuracy
        datetime last_updated
    }

    KNOWLEDGE_MASTERY {
        bigint id PK
        bigint student_profile_id FK
        bigint knowledge_point_id FK
        decimal mastery_level "0-100"
        int practice_count
    }
```

---

## 8. 系统架构图（分层 + AI 模块）

```mermaid
flowchart TB
    subgraph 客户端层
        Web[Web 前端<br/>React/Vue]
        Mobile[可选：移动端/H5]
    end

    subgraph 网关层
        Gateway[API Gateway<br/>鉴权 / 限流 / 路由]
    end

    subgraph 业务服务层
        AuthSvc[用户认证服务]
        StudentSvc[学生服务]
        TeacherSvc[教师管理服务]
        AssignmentSvc[作业管理服务]
        SubmissionSvc[提交与历史服务]
        ReportSvc[分析报告服务]
    end

    subgraph AI能力层
        OCR[OCR 识别模块<br/>文字/公式/手写识别]
        Parser[题目解析模块<br/>题号/题型/作答分离]
        Grader[自动批改模块<br/>规则+语义匹配]
        Analyzer[分析引擎<br/>薄弱点/正确率统计]
        Recommender[推荐引擎<br/>二八开+难度调节]
        LLM[大模型服务<br/>解题讲解生成]
    end

    subgraph 数据层
        MySQL[(MySQL<br/>业务主库)]
        Redis[(Redis<br/>缓存/任务队列)]
        OSS[(对象存储 OSS<br/>作业图片)]
        ES[(可选：Elasticsearch<br/>题目/知识点检索)]
    end

    subgraph 基础设施
        MQ[消息队列<br/>异步批改任务]
        Monitor[日志监控<br/>Prometheus/Grafana]
    end

    Web --> Gateway
    Mobile --> Gateway

    Gateway --> AuthSvc
    Gateway --> StudentSvc
    Gateway --> TeacherSvc
    Gateway --> AssignmentSvc
    Gateway --> SubmissionSvc
    Gateway --> ReportSvc

    SubmissionSvc -->|上传图片| OSS
    SubmissionSvc -->|发布任务| MQ

    MQ --> OCR
    OCR --> Parser
    Parser --> Grader
    Grader --> Analyzer
    Analyzer --> Recommender
    Grader --> LLM
    Analyzer --> LLM

    AuthSvc --> MySQL
    StudentSvc --> MySQL
    TeacherSvc --> MySQL
    AssignmentSvc --> MySQL
    SubmissionSvc --> MySQL
    ReportSvc --> MySQL

    Recommender --> MySQL
    Recommender --> Redis
    AssignmentSvc --> ES

    OCR -.-> Monitor
    Grader -.-> Monitor
    LLM -.-> Monitor
```

---

## 9. 作业提交状态机图

```mermaid
stateDiagram-v2
    [*] --> 待提交 : 学生收到作业

    待提交 --> 上传中 : 选择图片上传
    上传中 --> 待提交 : 上传失败/取消
    上传中 --> 待批改 : 上传成功

    待批改 --> OCR识别中 : 进入批改队列
    OCR识别中 --> 批改失败 : OCR无法识别
    OCR识别中 --> 批改中 : 识别成功

    批改中 --> 批改失败 : 题目匹配失败
    批改中 --> 分析中 : 批改完成

    分析中 --> 分析失败 : 分析异常
    分析中 --> 已完成 : 分析+推荐完成

    批改失败 --> 待提交 : 学生重新上传
    分析失败 --> 分析中 : 系统自动重试

    已完成 --> [*]

    note right of 批改中
        标记每题：对/错/部分正确
        保存原始作答与解析结果
    end note

    note right of 分析中
        错题讲解生成
        知识点画像更新
        推荐 3-5 道题
    end note

    note right of 已完成
        学生可查看报告
        教师可查看历史与分析
    end note
```

---

## 10. 推荐引擎内部决策流程（细化）

```mermaid
flowchart TD
    Start([触发推荐]) --> Load[加载本次批改结果]
    Load --> LoadHist[加载学生历史画像]
    
    LoadHist --> CalcRate[计算本次正确率]
    CalcRate --> Split{正确率分级}

    Split -->|≥ 90% 全对或近全对| LevelA[Level A：鼓励为主]
    Split -->|60%-89% 中等| LevelB[Level B：均衡巩固]
    Split -->|＜ 60% 错误较多| LevelC[Level C：补救为主]

    LevelA --> CheckKey{含高考重点考点?}
    CheckKey -->|是| KeyMsg[生成考点强调文案]
    CheckKey -->|否| NormalMsg[常规模块]
    KeyMsg --> PickA[选题：3-5题<br/>20%错题型 + 80%拓展]
    NormalMsg --> PickA

    LevelB --> PickB[选题：3-5题<br/>80%错题知识点 + 20%已对巩固]
    LevelC --> DownDiff[难度下调 1 档]
    DownDiff --> PickC[选题：3-5题<br/>100%聚焦薄弱点基础题]

    PickA & PickB & PickC --> Filter[过滤近期已做题目]
    Filter --> Count{题目数量 3-5?}
    Count -->|不足3| Supplement[从题库补充同知识点题]
    Count -->|超过5| Trim[按优先级截断至5题]
    Count -->|合适| Output[输出推荐列表]

    Supplement --> Output
    Trim --> Output
    Output --> Save[写入推荐记录]
    Save --> End([返回给学生])
```

---

## 11. 教师端数据查看权限与统计视图

```mermaid
flowchart TB
    Teacher([教师登录]) --> Dashboard[教师工作台]

    Dashboard --> StudentView[学生维度]
    Dashboard --> AssignmentView[作业维度]
    Dashboard --> AnalysisView[分析维度]

    StudentView --> S1[学生列表]
    S1 --> S2[单个学生详情]
    S2 --> S3[历次作业提交]
    S2 --> S4[知识掌握雷达图]
    S2 --> S5[正确率趋势折线图]

    AssignmentView --> A1[作业列表]
    A1 --> A2[提交率 / 平均分]
    A1 --> A3[全班错题 Top N]
    A1 --> A4[各题正确率分布]

    AnalysisView --> R1[分析记录列表]
    R1 --> R2[查看单次完整报告]
    R2 --> R3[错题讲解详情]
    R2 --> R4[推荐题目记录]
    R2 --> R5[学生反馈/完成状态]
```

---

## 12. 核心 API 模块划分（便于后续开发）

```mermaid
flowchart LR
    subgraph 认证模块
        API1[POST /auth/login]
        API2[POST /auth/logout]
    end

    subgraph 学生模块
        API3[GET /student/profile]
        API4[GET /student/history]
        API5[GET /student/knowledge-map]
    end

    subgraph 作业模块
        API6[POST /assignments 教师创建]
        API7[GET /assignments 列表]
        API8[GET /assignments/:id 详情]
    end

    subgraph 提交与批改
        API9[POST /submissions/upload]
        API10[GET /submissions/:id/status]
        API11[GET /submissions/:id/result]
    end

    subgraph 分析推荐
        API12[GET /analysis/:submissionId]
        API13[GET /recommendations/:submissionId]
    end

    subgraph 教师管理
        API14[CRUD /admin/students]
        API15[CRUD /admin/assignments]
        API16[GET /admin/analytics/class]
        API17[GET /admin/analytics/student/:id]
    end
```

---

## 设计要点对照表

| 图表 | 解决什么问题 |
|------|-------------|
| **ER 图** | 表结构、主外键、一次作业从提交到推荐的数据落点 |
| **架构图** | 前后端分工、AI 模块边界、异步批改与存储 |
| **状态机** | 作业从上传到完成的可追踪状态 |
| **推荐引擎** | 高/中/低正确率下的选题与难度策略 |
| **教师视图** | 管理端要看到哪些统计与明细 |
| **API 划分** | 后续按模块拆分开发的接口边界 |

---

如果你希望进入开发阶段，我可以接着帮你输出：

1. **技术选型方案**（前端 / 后端 / OCR / LLM 组合建议）  
2. **MVP 功能优先级**（第一版先做哪些、后做哪些）  
3. **可直接落地的项目目录结构 + 数据库建表 SQL**

---

**User**

##情况说明：

1、技术栈：我对 java、springboot、mysql、redis、Mybatis Flux/Mybatis Plus、langchain4j、vue 比较熟悉。

2、数据库建表：每一个表都必须有 createTime（创建时间）、updateTime（更新时间） 和 isDelete（逻辑删除）三个字段。

请不要直接进入开发，根据我提供给你的信息，请你继续输出。

---

**Cursor**

根据你熟悉的技术栈和建表规范，下面继续输出 **技术选型、MVP 规划、完整建表 SQL、项目结构与分阶段计划**。仍停留在方案与设计阶段，不涉及具体代码开发。

---

# 一、技术选型方案

## 1.1 总体架构

```mermaid
flowchart TB
    subgraph 前端
        Vue3[Vue 3 + Vite]
        UI[Element Plus]
        Pinia[Pinia 状态管理]
        Axios[Axios HTTP]
    end

    subgraph 后端
        SB[Spring Boot 3.x]
        Security[Spring Security + JWT]
        MP[MyBatis-Plus]
        LC4j[LangChain4j]
    end

    subgraph 中间件
        MySQL[(MySQL 8.0)]
        Redis[(Redis 7)]
    end

    subgraph 外部能力
        OCR[OCR 服务<br/>百度/腾讯/阿里云 API]
        LLM[大模型 API<br/>通义/DeepSeek/智谱等]
        OSS[对象存储<br/>MinIO / 阿里云 OSS]
    end

    Vue3 --> SB
    SB --> MySQL
    SB --> Redis
    SB --> OCR
    SB --> LC4j
    LC4j --> LLM
    SB --> OSS
```

## 1.2 各层选型说明

| 层级 | 选型 | 说明 |
|------|------|------|
| **前端** | Vue 3 + Vite + Element Plus | 与你现有技能匹配；管理端表格、表单、上传组件成熟 |
| **状态管理** | Pinia | 管理用户信息、作业列表、批改结果缓存 |
| **后端框架** | Spring Boot 3.x | 主业务、鉴权、文件上传、异步任务 |
| **ORM** | MyBatis-Plus | 逻辑删除、分页、代码生成；若你更熟 MyBatis-Flex 可替换 |
| **安全** | Spring Security + JWT | 学生/教师角色隔离 |
| **缓存/队列** | Redis | 会话、批改任务状态、热点题库缓存 |
| **AI 编排** | LangChain4j | 错题讲解生成、鼓励语、分题型 Prompt 模板 |
| **OCR** | 第三方 API（首期） | 手写/印刷识别；后期可评估 PaddleOCR 自建 |
| **文件存储** | MinIO（开发）/ OSS（生产） | 存作业图片 |
| **异步任务** | Spring `@Async` + Redis 队列（首期） | 批改链路耗时，避免阻塞上传接口；后期可升级 RabbitMQ |

## 1.3 LangChain4j 职责边界

```mermaid
flowchart LR
    Input[批改结果 + 题目信息] --> LC[LangChain4j]
    
    LC --> P1[Prompt：选择题讲解模板]
    LC --> P2[Prompt：填空题讲解模板]
    LC --> P3[Prompt：简答题讲解模板]
    LC --> P4[Prompt：实验题讲解模板]
    LC --> P5[Prompt：鼓励语 + 考点提醒]
    
    P1 & P2 & P3 & P4 --> Output[结构化 JSON 输出]
    P5 --> Output2[文本反馈]
```

**建议：** 批改判分（对/错）尽量用 **规则 + 关键词匹配** 保证稳定性；LangChain4j 主要负责 **讲解、思路、步骤、鼓励语** 等自然语言内容。

## 1.4 Redis 使用场景

| Key 模式 | 用途 | TTL |
|----------|------|-----|
| `token:{userId}` | JWT 黑名单/会话 | 与 token 过期一致 |
| `submission:status:{id}` | 批改进度（OCR中/批改中/分析中） | 24h |
| `question:bank:chapter:{id}` | 题库章节缓存 | 1h |
| `student:mastery:{studentId}` | 知识掌握度快照 | 30min |
| `lock:grading:{submissionId}` | 防止重复批改 | 5min |

---

# 二、MVP 功能优先级

## 2.1 分期规划

```mermaid
gantt
    title MVP 分期（建议）
    dateFormat YYYY-MM-DD
    section P0 核心闭环
    用户登录与角色权限           :p0a, 2026-06-01, 5d
    学生上传作业+图片存储         :p0b, after p0a, 5d
    OCR识别+题目匹配+自动批改     :p0c, after p0b, 10d
    错题讲解(LangChain4j)        :p0d, after p0c, 7d
    学生查看批改报告              :p0e, after p0d, 3d
    section P1 个性化
    知识点标签与掌握度            :p1a, after p0e, 7d
    推荐引擎(3-5题/二八开)        :p1b, after p1a, 7d
    高/低正确率差异化反馈           :p1c, after p1b, 5d
    section P2 教师端
    学生管理                     :p2a, after p1c, 5d
    作业管理(创建/发布)            :p2b, after p2a, 5d
    历史记录与分析统计              :p2c, after p2b, 7d
    section P3 增强
    题库批量导入                  :p3a, after p2c, 5d
    全班数据分析看板               :p3b, after p3a, 7d
    消息通知(批改完成)             :p3c, after p3b, 3d
```

## 2.2 功能优先级明细

### P0 — 必须做（跑通「上传 → 批改 → 看报告」）

| 功能 | 学生端 | 教师端 |
|------|--------|--------|
| 登录/登出 | ✅ | ✅ |
| 上传作业图片 | ✅ | — |
| OCR + 批改 | 后台 | — |
| 错题讲解展示 | ✅ | — |
| 批改状态查询 | ✅ | — |

### P1 — 核心价值（个性化）

| 功能 | 说明 |
|------|------|
| 知识点关联 | 每题绑定知识点 |
| 学生知识画像 | 按历史更新掌握度 |
| 推荐 3~5 题 | 二八开 + 难度调节 |
| 差异化反馈 | 高正确率鼓励+考点；低正确率降难度 |

### P2 — 教师管理

| 功能 | 说明 |
|------|------|
| 学生 CRUD | 班级、学生基本信息 |
| 作业 CRUD | 创建、发布、截止 |
| 历史记录 | 按学生/作业查提交 |
| 分析记录 | 答题情况、薄弱点、推荐记录 |

### P3 — 体验增强（可后置）

- 题库 Excel 导入
- 班级数据看板（错题 Top、正确率趋势）
- WebSocket 批改完成通知
- 批量导出报告

---

# 三、数据库建表 SQL

## 3.1 规范说明

| 规范项 | 约定 |
|--------|------|
| 表名 | 小写 + 下划线，如 `biz_submission` |
| 主键 | `id BIGINT UNSIGNED AUTO_INCREMENT` |
| 公共字段 | 每表必含 `create_time`、`update_time`、`is_delete` |
| 逻辑删除 | `is_delete TINYINT DEFAULT 0`（0=正常，1=已删） |
| 时间 | `DATETIME`，默认 `CURRENT_TIMESTAMP` |
| 字符集 | `utf8mb4` |
| 引擎 | `InnoDB` |

## 3.2 完整建表脚本

```sql
-- ============================================================
-- 高中生物作业批改系统 - 数据库初始化脚本
-- 规范：每表含 create_time / update_time / is_delete
-- ============================================================

CREATE DATABASE IF NOT EXISTS bio_homework DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE bio_homework;

-- -----------------------------------------------------------
-- 1. 用户与组织
-- -----------------------------------------------------------

CREATE TABLE sys_user (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    username        VARCHAR(64)     NOT NULL COMMENT '登录账号',
    password        VARCHAR(128)    NOT NULL COMMENT '密码（BCrypt）',
    role            TINYINT         NOT NULL COMMENT '角色：1-学生 2-教师 3-管理员',
    status          TINYINT         NOT NULL DEFAULT 1 COMMENT '状态：0-禁用 1-启用',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    UNIQUE KEY uk_username (username, is_delete)
) ENGINE=InnoDB COMMENT='系统用户表';

CREATE TABLE biz_teacher (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    user_id         BIGINT UNSIGNED NOT NULL COMMENT '关联 sys_user.id',
    name            VARCHAR(64)     NOT NULL COMMENT '教师姓名',
    subject         VARCHAR(32)     NOT NULL DEFAULT '生物' COMMENT '任教科目',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_user_id (user_id)
) ENGINE=InnoDB COMMENT='教师信息表';

CREATE TABLE biz_class (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    teacher_id      BIGINT UNSIGNED NOT NULL COMMENT '关联 biz_teacher.id',
    name            VARCHAR(64)     NOT NULL COMMENT '班级名称',
    grade           VARCHAR(16)     NOT NULL COMMENT '年级：高一/高二/高三',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_teacher_id (teacher_id)
) ENGINE=InnoDB COMMENT='班级表';

CREATE TABLE biz_student (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    user_id         BIGINT UNSIGNED NOT NULL COMMENT '关联 sys_user.id',
    class_id        BIGINT UNSIGNED NOT NULL COMMENT '关联 biz_class.id',
    name            VARCHAR(64)     NOT NULL COMMENT '学生姓名',
    student_no      VARCHAR(32)     DEFAULT NULL COMMENT '学号',
    grade           VARCHAR(16)     NOT NULL COMMENT '年级：高一/高二/高三',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_user_id (user_id),
    KEY idx_class_id (class_id)
) ENGINE=InnoDB COMMENT='学生信息表';

-- -----------------------------------------------------------
-- 2. 知识点与题库
-- -----------------------------------------------------------

CREATE TABLE biz_knowledge_point (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    parent_id       BIGINT UNSIGNED DEFAULT 0 COMMENT '父知识点ID，0为顶级',
    name            VARCHAR(128)    NOT NULL COMMENT '知识点名称',
    chapter         VARCHAR(64)     DEFAULT NULL COMMENT '所属章节',
    level           TINYINT         NOT NULL DEFAULT 1 COMMENT '级别：1-基础 2-重点 3-高考高频',
    sort_order      INT             NOT NULL DEFAULT 0 COMMENT '排序',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_parent_id (parent_id),
    KEY idx_chapter (chapter)
) ENGINE=InnoDB COMMENT='知识点表';

CREATE TABLE biz_question (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    knowledge_point_id  BIGINT UNSIGNED NOT NULL COMMENT '关联知识点',
    question_type       TINYINT         NOT NULL COMMENT '题型：1-选择 2-填空 3-简答 4-实验',
    content             TEXT            NOT NULL COMMENT '题目内容',
    standard_answer     TEXT            NOT NULL COMMENT '标准答案',
    analysis            TEXT            DEFAULT NULL COMMENT '题目解析（可选，供参考）',
    difficulty          TINYINT         NOT NULL DEFAULT 2 COMMENT '难度：1-易 2-中 3-难',
    exam_importance     TINYINT         NOT NULL DEFAULT 1 COMMENT '考情：1-普通 2-高考重点',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_knowledge_point_id (knowledge_point_id),
    KEY idx_question_type (question_type),
    KEY idx_difficulty (difficulty)
) ENGINE=InnoDB COMMENT='题库表';

-- -----------------------------------------------------------
-- 3. 作业
-- -----------------------------------------------------------

CREATE TABLE biz_assignment (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    teacher_id      BIGINT UNSIGNED NOT NULL COMMENT '创建教师',
    class_id        BIGINT UNSIGNED NOT NULL COMMENT '布置班级',
    title           VARCHAR(128)    NOT NULL COMMENT '作业标题',
    assignment_type TINYINT         NOT NULL DEFAULT 1 COMMENT '类型：1-课题本 2-试卷 3-练习',
    description     VARCHAR(512)    DEFAULT NULL COMMENT '作业说明',
    deadline        DATETIME        DEFAULT NULL COMMENT '截止时间',
    status          TINYINT         NOT NULL DEFAULT 0 COMMENT '状态：0-草稿 1-已发布 2-已关闭',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_teacher_id (teacher_id),
    KEY idx_class_id (class_id),
    KEY idx_status (status)
) ENGINE=InnoDB COMMENT='作业表';

CREATE TABLE biz_assignment_question (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    assignment_id   BIGINT UNSIGNED NOT NULL COMMENT '关联作业',
    question_id     BIGINT UNSIGNED NOT NULL COMMENT '关联题目',
    sort_order      INT             NOT NULL DEFAULT 0 COMMENT '题号顺序',
    score           DECIMAL(5,1)    NOT NULL DEFAULT 0 COMMENT '该题分值',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_assignment_id (assignment_id),
    KEY idx_question_id (question_id)
) ENGINE=InnoDB COMMENT='作业-题目关联表';

-- -----------------------------------------------------------
-- 4. 提交与批改
-- -----------------------------------------------------------

CREATE TABLE biz_submission (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    student_id      BIGINT UNSIGNED NOT NULL COMMENT '提交学生',
    assignment_id   BIGINT UNSIGNED NOT NULL COMMENT '关联作业',
    status          TINYINT         NOT NULL DEFAULT 0 COMMENT '状态：0-待批改 1-OCR中 2-批改中 3-分析中 4-已完成 5-失败',
    accuracy_rate   DECIMAL(5,2)    DEFAULT NULL COMMENT '正确率（%）',
    total_score     DECIMAL(6,1)    DEFAULT NULL COMMENT '总得分',
    submitted_at    DATETIME        DEFAULT NULL COMMENT '提交时间',
    completed_at    DATETIME        DEFAULT NULL COMMENT '批改完成时间',
    fail_reason     VARCHAR(256)    DEFAULT NULL COMMENT '失败原因',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_student_id (student_id),
    KEY idx_assignment_id (assignment_id),
    KEY idx_status (status)
) ENGINE=InnoDB COMMENT='作业提交表';

CREATE TABLE biz_submission_image (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    submission_id   BIGINT UNSIGNED NOT NULL COMMENT '关联提交',
    image_url       VARCHAR(512)    NOT NULL COMMENT '图片地址',
    page_order      INT             NOT NULL DEFAULT 1 COMMENT '页码顺序',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_submission_id (submission_id)
) ENGINE=InnoDB COMMENT='提交图片表';

CREATE TABLE biz_answer_record (
    id                      BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    submission_id           BIGINT UNSIGNED NOT NULL COMMENT '关联提交',
    assignment_question_id  BIGINT UNSIGNED NOT NULL COMMENT '关联作业题目',
    result                  TINYINT         NOT NULL COMMENT '结果：1-正确 2-错误 3-部分正确',
    student_answer_raw      TEXT            DEFAULT NULL COMMENT 'OCR原始作答',
    student_answer_parsed   TEXT            DEFAULT NULL COMMENT '解析后作答',
    score_obtained          DECIMAL(5,1)    DEFAULT 0 COMMENT '该题得分',
    create_time             DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time             DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete               TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_submission_id (submission_id),
    KEY idx_assignment_question_id (assignment_question_id)
) ENGINE=InnoDB COMMENT='答题记录表';

CREATE TABLE biz_wrong_answer_analysis (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    answer_record_id    BIGINT UNSIGNED NOT NULL COMMENT '关联答题记录',
    correct_answer      TEXT            NOT NULL COMMENT '正确答案',
    solution_idea       TEXT            DEFAULT NULL COMMENT '解题思路',
    solution_steps      TEXT            DEFAULT NULL COMMENT '解题步骤',
    question_type       TINYINT         NOT NULL COMMENT '题型：1-选择 2-填空 3-简答 4-实验',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    UNIQUE KEY uk_answer_record_id (answer_record_id, is_delete)
) ENGINE=InnoDB COMMENT='错题分析表';

-- -----------------------------------------------------------
-- 5. 分析报告与推荐
-- -----------------------------------------------------------

CREATE TABLE biz_analysis_report (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    submission_id       BIGINT UNSIGNED NOT NULL COMMENT '关联提交',
    performance_level   TINYINT         NOT NULL COMMENT '表现：1-高 2-中 3-低',
    encouragement_msg   TEXT            DEFAULT NULL COMMENT '鼓励语',
    gaokao_key_reminder TEXT            DEFAULT NULL COMMENT '高考考点提醒',
    summary             TEXT            DEFAULT NULL COMMENT '整体分析摘要',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    UNIQUE KEY uk_submission_id (submission_id, is_delete)
) ENGINE=InnoDB COMMENT='分析报告表';

CREATE TABLE biz_weak_knowledge (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    analysis_report_id  BIGINT UNSIGNED NOT NULL COMMENT '关联分析报告',
    knowledge_point_id  BIGINT UNSIGNED NOT NULL COMMENT '关联知识点',
    mastery_score       DECIMAL(5,2)    DEFAULT NULL COMMENT '掌握度（%）',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_analysis_report_id (analysis_report_id),
    KEY idx_knowledge_point_id (knowledge_point_id)
) ENGINE=InnoDB COMMENT='薄弱知识点表';

CREATE TABLE biz_recommendation (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    analysis_report_id  BIGINT UNSIGNED NOT NULL COMMENT '关联分析报告',
    total_count         TINYINT         NOT NULL COMMENT '推荐题数（3-5）',
    strategy            TINYINT         NOT NULL COMMENT '策略：1-巩固 2-补救 3-混合',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_analysis_report_id (analysis_report_id)
) ENGINE=InnoDB COMMENT='推荐记录表';

CREATE TABLE biz_recommended_question (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    recommendation_id   BIGINT UNSIGNED NOT NULL COMMENT '关联推荐记录',
    question_id         BIGINT UNSIGNED NOT NULL COMMENT '关联题目',
    source_type         TINYINT         NOT NULL COMMENT '来源：1-错题相关(80%) 2-已对巩固(20%)',
    weight              DECIMAL(3,2)    NOT NULL DEFAULT 0.80 COMMENT '权重',
    difficulty_adjusted TINYINT         NOT NULL DEFAULT 2 COMMENT '调整后难度：1-降 2-不变 3-升',
    sort_order          INT             NOT NULL DEFAULT 0 COMMENT '推荐顺序',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    KEY idx_recommendation_id (recommendation_id),
    KEY idx_question_id (question_id)
) ENGINE=InnoDB COMMENT='推荐题目明细表';

-- -----------------------------------------------------------
-- 6. 学生画像
-- -----------------------------------------------------------

CREATE TABLE biz_student_profile (
    id              BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    student_id      BIGINT UNSIGNED NOT NULL COMMENT '关联学生',
    overall_accuracy DECIMAL(5,2)   DEFAULT NULL COMMENT '总体正确率（%）',
    create_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time     DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete       TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    UNIQUE KEY uk_student_id (student_id, is_delete)
) ENGINE=InnoDB COMMENT='学生画像表';

CREATE TABLE biz_knowledge_mastery (
    id                  BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键',
    student_profile_id  BIGINT UNSIGNED NOT NULL COMMENT '关联学生画像',
    knowledge_point_id  BIGINT UNSIGNED NOT NULL COMMENT '关联知识点',
    mastery_level       DECIMAL(5,2)    NOT NULL DEFAULT 0 COMMENT '掌握度 0-100',
    practice_count      INT             NOT NULL DEFAULT 0 COMMENT '练习次数',
    create_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    update_time         DATETIME        NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    is_delete           TINYINT         NOT NULL DEFAULT 0 COMMENT '逻辑删除：0-否 1-是',
    PRIMARY KEY (id),
    UNIQUE KEY uk_profile_knowledge (student_profile_id, knowledge_point_id, is_delete),
    KEY idx_knowledge_point_id (knowledge_point_id)
) ENGINE=InnoDB COMMENT='知识点掌握度表';
```

## 3.3 表清单（共 18 张）

| 分类 | 表名 | 说明 |
|------|------|------|
| 用户 | `sys_user` | 登录账号 |
| 组织 | `biz_teacher` / `biz_class` / `biz_student` | 教师、班级、学生 |
| 知识 | `biz_knowledge_point` / `biz_question` | 知识点、题库 |
| 作业 | `biz_assignment` / `biz_assignment_question` | 作业及题目 |
| 批改 | `biz_submission` / `biz_submission_image` / `biz_answer_record` / `biz_wrong_answer_analysis` | 提交、图片、答题、错题 |
| 分析 | `biz_analysis_report` / `biz_weak_knowledge` / `biz_recommendation` / `biz_recommended_question` | 报告、薄弱点、推荐 |
| 画像 | `biz_student_profile` / `biz_knowledge_mastery` | 学生整体与知识点掌握 |

## 3.4 MyBatis-Plus 实体基类建议

后续开发时可统一继承（此处仅设计，不写代码）：

```java
// 设计示意 — 所有 Entity 继承此基类
public abstract class BaseEntity {
    private Long id;
    private LocalDateTime createTime;
    private LocalDateTime updateTime;
    @TableLogic
    private Integer isDelete;  // 0-正常 1-删除
}
```

---

# 四、项目目录结构

## 4.1 后端（Spring Boot 多模块）

```
bio-homework/
├── pom.xml                          # 父 POM
├── bio-common/                      # 公共模块
│   ├── constant/                    # 枚举、常量（RoleEnum, QuestionTypeEnum...）
│   ├── exception/                   # 全局异常、BusinessException
│   ├── result/                      # Result<T> 统一响应
│   └── utils/                       # 工具类
├── bio-model/                       # 实体与 DTO
│   ├── entity/                      # 数据库实体（继承 BaseEntity）
│   ├── dto/                         # 请求/响应 DTO
│   └── vo/                          # 视图对象
├── bio-mapper/                      # MyBatis-Plus Mapper
├── bio-service/                     # 业务逻辑
│   ├── auth/                        # 认证
│   ├── student/                     # 学生
│   ├── teacher/                     # 教师
│   ├── assignment/                  # 作业
│   ├── submission/                  # 提交
│   ├── grading/                     # 批改（OCR + 判分）
│   ├── analysis/                    # 分析
│   ├── recommendation/              # 推荐引擎
│   └── ai/                          # LangChain4j 封装
│       ├── prompt/                  # 分题型 Prompt 模板
│       └── chain/                   # AI 调用链
├── bio-api/                         # 启动模块
│   ├── controller/
│   ├── config/                      # Security, Redis, OSS, LangChain4j
│   ├── task/                        # 异步批改任务
│   └── BioHomeworkApplication.java
└── sql/
    └── init.sql                     # 建表脚本
```

## 4.2 前端（Vue 3）

```
bio-homework-web/
├── src/
│   ├── api/                         # 接口封装
│   │   ├── auth.js
│   │   ├── submission.js
│   │   ├── assignment.js
│   │   └── admin.js
│   ├── views/
│   │   ├── login/
│   │   ├── student/                 # 学生端
│   │   │   ├── home/
│   │   │   ├── upload/              # 上传作业
│   │   │   ├── report/              # 批改报告
│   │   │   └── history/             # 历史记录
│   │   └── admin/                   # 教师端
│   │       ├── student/             # 学生管理
│   │       ├── assignment/          # 作业管理
│   │       ├── submission/          # 提交历史
│   │       └── analytics/           # 分析统计
│   ├── components/
│   │   ├── ImageUploader/
│   │   ├── GradingReport/           # 批改报告组件
│   │   └── QuestionCard/            # 题目卡片
│   ├── stores/                      # Pinia
│   ├── router/
│   └── utils/
└── vite.config.js
```

---

# 五、核心模块职责与接口边界

```mermaid
flowchart TB
    subgraph Controller层
        C1[AuthController]
        C2[SubmissionController]
        C3[AssignmentController]
        C4[AdminController]
        C5[ReportController]
    end

    subgraph Service层
        S1[SubmissionService<br/>上传/状态查询]
        S2[GradingService<br/>OCR+判分编排]
        S3[AnalysisService<br/>统计+薄弱点]
        S4[RecommendationService<br/>选题策略]
        S5[AiExplanationService<br/>LangChain4j]
    end

    C2 --> S1
    S1 -->|异步| S2
    S2 --> S3
    S3 --> S4
    S3 --> S5
    S2 --> S5
```

| 模块 | 输入 | 输出 | 是否调用 AI |
|------|------|------|-------------|
| **GradingService** | 图片 URL + 作业题目 | 答题记录（对/错） | OCR 是；判分首期规则为主 |
| **AiExplanationService** | 错题 + 题型 + 标准答案 | 思路、步骤、讲解 | ✅ LangChain4j |
| **AnalysisService** | 答题记录 | 正确率、薄弱知识点、表现等级 | 鼓励语/摘要可选 AI |
| **RecommendationService** | 分析结果 + 历史画像 | 3~5 道推荐题 | ❌ 规则选题 |

---

# 六、关键技术方案补充

## 6.1 批改链路（异步）

```mermaid
sequenceDiagram
    participant API as SubmissionController
    participant Svc as SubmissionService
    participant Redis
    participant Task as GradingTask
    participant OCR as OCR API
    participant AI as LangChain4j

    API->>Svc: 上传图片
    Svc->>Svc: 保存 submission + image
    Svc->>Redis: 设置 status=OCR中
    Svc->>Task: @Async 触发批改
    Svc-->>API: 返回 submissionId

    Task->>OCR: 识别图片文字
    Task->>Task: 题目匹配 + 规则判分
    Task->>Redis: status=分析中

    Task->>AI: 批量生成错题讲解
    Task->>Task: 分析 + 推荐
    Task->>Redis: status=已完成
```

## 6.2 表现等级划分（与需求对齐）

| 等级 | 正确率 | 策略 |
|------|--------|------|
| **高** | ≥ 80% | 鼓励 + 高考考点提醒 + 推荐偏拓展（二八开） |
| **中** | 60% ~ 79% | 标准讲解 + 均衡推荐 |
| **低** | < 60% | 鼓励 + 完整讲解 + 难度下调 + 薄弱点题 |

## 6.3 枚举常量建议（便于前后端统一）

| 枚举 | 值 |
|------|-----|
| `UserRole` | 1-STUDENT, 2-TEACHER, 3-ADMIN |
| `QuestionType` | 1-CHOICE, 2-FILL, 3-SHORT, 4-EXPERIMENT |
| `SubmissionStatus` | 0-PENDING, 1-OCR, 2-GRADING, 3-ANALYZING, 4-COMPLETED, 5-FAILED |
| `AnswerResult` | 1-CORRECT, 2-WRONG, 3-PARTIAL |
| `PerformanceLevel` | 1-HIGH, 2-MEDIUM, 3-LOW |
| `RecommendSource` | 1-WRONG_RELATED, 2-CORRECT_RELATED |

---

# 七、开发前 Checklist

在进入编码前，建议先确认：

| 序号 | 待确认项 | 建议 |
|------|----------|------|
| 1 | OCR 服务商 | 首期选一家 API（百度/腾讯），需手写体识别 |
| 2 | 大模型 | LangChain4j 对接通义/DeepSeek 等，需 API Key |
| 3 | 对象存储 | 本地 MinIO 还是云 OSS |
| 4 | 作业与题目关系 | 首期：教师预设作业+题库；学生上传图片后按题号匹配 |
| 5 | 判分策略 | 选择题精确匹配；填空/简答关键词+AI 辅助 |
| 6 | 部署环境 | 单机 Docker Compose 即可支撑 MVP |

---

以上是完整的设计输出。你确认 OCR/大模型选型和 MVP 范围后，我可以再帮你输出 **接口文档（OpenAPI 风格）** 或 **LangChain4j Prompt 模板设计**，仍保持方案阶段、不直接写项目代码。你想先看哪一部分？

---

**User**

1、我没有学习过 Spring Security 框架，不要使用该框架。
2、你的 MVP 功能优先级的 2.1 分期规划部分，mermaid 语法图生成错误，请你重新生成。

---

**Cursor**

按你的两点要求更新：**去掉 Spring Security**，并 **修正 MVP 分期 Mermaid 图**（原图里任务名中的 `+`、`/`、括号等字符会导致 Gantt 解析失败）。

---

# 一、鉴权方案调整（不使用 Spring Security）

## 1.1 推荐方案：JWT + 拦截器 + Redis

```mermaid
flowchart LR
    Login[登录接口] --> Verify[校验账号密码]
    Verify --> JWT[生成 JWT Token]
    JWT --> Redis[Redis 存储 Token]
    Redis --> Return[返回 Token 给前端]

    Request[后续请求] --> Interceptor[自定义拦截器]
    Interceptor --> ParseJWT[解析 JWT]
    ParseJWT --> CheckRedis[Redis 校验是否有效]
    CheckRedis --> Pass[放行到 Controller]
```

| 组件 | 作用 |
|------|------|
| **JWT** | 携带 userId、role 等信息，无状态 |
| **Redis** | 存 Token，支持登出失效、单点登录 |
| **HandlerInterceptor** | 拦截需登录的接口，校验 Token |
| **自定义注解 `@RequireRole`** | 标记接口所需角色（学生/教师） |

## 1.2 与 Spring Security 的对比

| 项目 | Spring Security | JWT + 拦截器（推荐） |
|------|-----------------|----------------------|
| 学习成本 | 较高 | 低，与你现有 Spring Boot 知识衔接 |
| 配置复杂度 | 过滤器链、配置类多 | 一个拦截器 + 一个工具类即可 |
| 灵活性 | 强但上手慢 | 够用，逻辑清晰 |
| 角色控制 | `@PreAuthorize` | 自定义 `@RequireRole` + 拦截器判断 |

## 1.3 技术选型表（已更新）

| 层级 | 选型 | 说明 |
|------|------|------|
| 安全 | **JWT + 拦截器 + Redis** | 不使用 Spring Security |
| 后端 | Spring Boot 3.x | 主框架 |
| ORM | MyBatis-Plus | 逻辑删除、分页 |
| AI | LangChain4j | 错题讲解、鼓励语 |
| 缓存 | Redis | Token、批改状态、热点数据 |

## 1.4 鉴权流程示意

```mermaid
sequenceDiagram
    participant 前端
    participant 拦截器
    participant Redis
    participant Controller

    前端->>Controller: POST /auth/login（用户名+密码）
    Controller->>Redis: 存储 token:{userId}
    Controller->>前端: 返回 JWT

    前端->>拦截器: 请求头 Authorization: Bearer {token}
    拦截器->>拦截器: 解析 JWT，取 userId、role
    拦截器->>Redis: 校验 token 是否存在
    alt 有效
        拦截器->>Controller: 放行
    else 无效或过期
        拦截器->>前端: 401 未登录
    end
```

## 1.5 后端目录调整（auth 模块）

```
bio-service/
├── auth/
│   ├── JwtUtils.java           # 生成/解析 JWT
│   ├── AuthInterceptor.java    # 登录校验拦截器
│   ├── RequireRole.java        # 角色注解
│   └── AuthService.java        # 登录/登出逻辑
```

---

# 二、MVP 分期规划图（修正版）

## 2.1 原因说明

原 Gantt 任务名里含有 **`+`、`/`、括号** 等字符，Mermaid 会误解析，导致渲染失败。下面提供两个版本：**修正后的 Gantt** 和更稳妥的 **流程图版**。

## 2.2 修正版 Gantt 图

```mermaid
gantt
    title MVP分期规划
    dateFormat YYYY-MM-DD
    axisFormat %m-%d

    section P0核心闭环
    用户登录与角色权限       :p0a, 2026-06-01, 5d
    学生上传作业与图片存储   :p0b, after p0a, 5d
    OCR识别与自动批改        :p0c, after p0b, 10d
    错题讲解生成             :p0d, after p0c, 7d
    学生查看批改报告         :p0e, after p0d, 3d

    section P1个性化
    知识点标签与掌握度       :p1a, after p0e, 7d
    推荐引擎三至五题         :p1b, after p1a, 7d
    高低正确率差异化反馈     :p1c, after p1b, 5d

    section P2教师端
    学生管理                 :p2a, after p1c, 5d
    作业管理创建与发布       :p2b, after p2a, 5d
    历史记录与分析统计       :p2c, after p2b, 7d

    section P3增强
    题库批量导入             :p3a, after p2c, 5d
    全班数据分析看板         :p3b, after p3a, 7d
    批改完成消息通知         :p3c, after p3b, 3d
```

## 2.3 流程图版（兼容性更好）

若 Gantt 仍无法渲染，可用下面这张：

```mermaid
flowchart TD
    subgraph P0["P0 核心闭环（约30天）"]
        direction TB
        P0A[用户登录与角色权限<br/>5天] --> P0B[学生上传作业与图片存储<br/>5天]
        P0B --> P0C[OCR识别与自动批改<br/>10天]
        P0C --> P0D[错题讲解生成 LangChain4j<br/>7天]
        P0D --> P0E[学生查看批改报告<br/>3天]
    end

    subgraph P1["P1 个性化（约19天）"]
        direction TB
        P1A[知识点标签与掌握度<br/>7天] --> P1B[推荐引擎 3至5题<br/>7天]
        P1B --> P1C[高低正确率差异化反馈<br/>5天]
    end

    subgraph P2["P2 教师端（约17天）"]
        direction TB
        P2A[学生管理<br/>5天] --> P2B[作业管理 创建与发布<br/>5天]
        P2B --> P2C[历史记录与分析统计<br/>7天]
    end

    subgraph P3["P3 增强（约15天）"]
        direction TB
        P3A[题库批量导入<br/>5天] --> P3B[全班数据分析看板<br/>7天]
        P3B --> P3C[批改完成消息通知<br/>3天]
    end

    P0E --> P1A
    P1C --> P2A
    P2C --> P3A
```

## 2.4 分期明细表（与图对应）

| 阶段 | 周期 | 交付目标 |
|------|------|----------|
| **P0** | ~30 天 | 上传 → OCR → 批改 → AI 讲解 → 查看报告 |
| **P1** | ~19 天 | 知识点、推荐 3~5 题、差异化反馈 |
| **P2** | ~17 天 | 学生/作业/历史/分析管理 |
| **P3** | ~15 天 | 题库导入、看板、通知 |

---

# 三、架构图中鉴权部分（同步更新）

原架构里的 `Spring Security + JWT` 已替换为：

```mermaid
flowchart TB
    subgraph 前端
        Vue3[Vue 3 + Vite]
        UI[Element Plus]
    end

    subgraph 后端
        SB[Spring Boot 3.x]
        Auth[JWT + 拦截器 + Redis]
        MP[MyBatis-Plus]
        LC4j[LangChain4j]
    end

    subgraph 中间件
        MySQL[(MySQL 8.0)]
        Redis[(Redis 7)]
    end

    Vue3 --> Auth
    Auth --> SB
    SB --> MySQL
    SB --> Redis
    SB --> LC4j
```

---

# 四、P0 阶段接口清单（含鉴权，无 Spring Security）

| 接口 | 方法 | 鉴权 | 说明 |
|------|------|------|------|
| `/api/auth/login` | POST | 否 | 登录，返回 JWT |
| `/api/auth/logout` | POST | 是 | 登出，Redis 删除 Token |
| `/api/submissions/upload` | POST | 学生 | 上传作业图片 |
| `/api/submissions/{id}/status` | GET | 学生 | 查询批改进度 |
| `/api/submissions/{id}/result` | GET | 学生 | 获取批改报告 |

拦截器配置示意（设计阶段，非实现代码）：

- **白名单**：`/api/auth/login`、静态资源  
- **需登录**：其余 `/api/**`  
- **角色校验**：通过 `@RequireRole(STUDENT)` / `@RequireRole(TEACHER)` 标注



