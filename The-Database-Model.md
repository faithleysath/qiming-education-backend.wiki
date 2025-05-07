### 一、数据库概览 (Database Overview)

- **简介 (Introduction):** 本文档定义了"全校教育平台"项目中用于存储各类题目的核心数据表结构。题目是平台的核心资源，支持多种题型，用于练习、作业、考试等场景。

- **设计数据库 (Target Database):** PostgreSQL

- **核心表 (Core Tables):**

  - `questions`: 存储题目的基本信息、特定类型题目的答案/引导以及选择题的选项。
  - `topics`: 存储题目的主题分类。
  - `tags`: 存储题目标签。
  - `question_tags`: 题目与标签的关联表。

- **ER 图 (Entity Relationship Diagram):**

```mermaid
erDiagram
    questions ||--o{ question_tags : has
    questions }o--|| topics : belongs_to
    tags ||--o{ question_tags : has
    
    questions {
        UUID id PK
        TEXT question_text
        TEXT explanation
        ENUM difficulty
        INTEGER topic_id FK
        ENUM type
        JSONB options
        BOOLEAN judgement_answer
        TEXT blank_answers
        TEXT essay_answer_guideline
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }
    
    topics {
        SERIAL id PK
        VARCHAR name
        TEXT description
    }
    
    tags {
        SERIAL id PK
        VARCHAR name
    }
    
    question_tags {
        UUID question_id PK,FK
        INTEGER tag_id PK,FK
    }
```

- **通用约定 (General Conventions):**

  - **主键 (Primary Keys):** `questions` 表使用 `UUID`。`topics` 和 `tags` 表使用 `SERIAL` 自增整数。
  - **外键 (Foreign Keys):** 明确定义外键关系。`questions.topic_id` 关联 `topics.id`，建议使用 `ON DELETE SET NULL` 或 `ON DELETE RESTRICT` 策略。
  - **时间戳 (Timestamps):** 使用 `TIMESTAMP WITH TIME ZONE` (简写 `TIMESTAMP_TZ`)。
  - **枚举类型 (ENUM Types):** 使用 PostgreSQL 的 `ENUM` 类型。
  - **JSONB存储 (JSONB for Embedded Objects):** 选择题选项使用 `JSONB`。
  - **命名规范 (Naming Conventions):** 小写蛇形命名法 (snake_case)。

### 二、PostgreSQL ENUM 类型定义

```
CREATE TYPE question_difficulty_enum AS ENUM ('easy', 'medium', 'hard');
CREATE TYPE question_type_enum AS ENUM ('judgement', 'single_choice', 'multiple_choice', 'blank', 'essay');
```

### 三、模型/表详细文档

#### 1. 表名: `questions`

**业务描述:** 存储平台中所有题目的核心信息。

**字段/列定义:**



| **字段名**               | **数据类型**               | **约束**                                               | **描述**                                                     | **示例值 / 备注**                                            |
| ------------------------ | -------------------------- | ------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `id`                     | `UUID`                     | `PRIMARY KEY`, `DEFAULT gen_random_uuid()`             | 唯一标识符，主键                                             | `'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11'`                     |
| `question_text`          | `TEXT`                     | `NOT NULL`                                             | 题目的文本内容/题干                                          | `"以下哪个不是基本数据类型？"`                               |
| `explanation`            | `TEXT`                     | `NULLABLE`                                             | 题目的官方解析或说明                                         | `"字符串、数字、布尔值是基本数据类型..."`                    |
| `difficulty`             | `question_difficulty_enum` | `NOT NULL`                                             | 题目难度级别                                                 | `'medium'`                                                   |
| `topic_id`               | `INTEGER`                  | `NULLABLE`, `REFERENCES topics(id) ON DELETE SET NULL` | 关联到 `topics` 表的主题ID。如果主题被删除，此字段设为NULL。 | `101`                                                        |
| `type`                   | `question_type_enum`       | `NOT NULL`                                             | 题目类型                                                     | `'single_choice'`                                            |
| `options`                | `JSONB`                    | `NULLABLE`                                             | **选择题专属**: 存储选项的JSON数组。结构为 `[{"text": string, "isCorrect": boolean, "displayOrder": number}, ...]`。仅当 `type` 为 `'single_choice'` 或 `'multiple_choice'` 时有意义。 | `[{"text": "A", "isCorrect": false}, {"text": "B", "isCorrect": true}]` |
| `judgement_answer`       | `BOOLEAN`                  | `NULLABLE`                                             | **判断题专属**: 正确答案 (`true` 或 `false`)。仅当 `type` 为 `'judgement'`时有意义。 | `true`                                                       |
| `blank_answers`          | `TEXT`                     | `NULLABLE`                                             | **填空题专属**: 答案。建议存储为 JSON 数组字符串。仅当 `type` 为 `'blank'` 时有意义。 | `'["CPU", "内存"]'`                                          |
| `essay_answer_guideline` | `TEXT`                     | `NULLABLE`                                             | **问答题专属**: 参考答案、评分标准或答题指引。仅当 `type` 为 `'essay'` 时有意义。 | `"论点清晰，论据充分，结构完整..."`                          |
| `created_at`             | `TIMESTAMP WITH TIME ZONE` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`                | 记录创建时间                                                 | `"2025-05-07 14:30:00+08"`                                   |
| `updated_at`             | `TIMESTAMP WITH TIME ZONE` | `NOT NULL`, `DEFAULT CURRENT_TIMESTAMP`                | 记录最后更新时间。建议使用数据库触发器自动更新。             | `"2025-05-07 14:35:10+08"`                                   |

**索引 (Indexes):**

| **索引名**                  | **字段 (ASC/DESC)** | **类型** | **描述**                                         |
| --------------------------- | ------------------- | -------- | ------------------------------------------------ |
| `idx_questions_type`        | `type`              | `BTREE`  | 加速按题目类型筛选                               |
| `idx_questions_difficulty`  | `difficulty`        | `BTREE`  | 加速按题目难度筛选                               |
| `idx_questions_topic_id`    | `topic_id`          | `BTREE`  | 加速按主题ID筛选                                 |
| `idx_questions_created_at`  | `created_at DESC`   | `BTREE`  | 加速按创建时间降序排序                           |
| `idx_questions_options_gin` | `options`           | `GIN`    | 加速对 `options` JSONB 字段内部的查询 (如果需要) |

**注意事项/业务规则:**

- `options`, `judgement_answer`, `blank_answers`, `essay_answer_guideline` 的填充和使用依赖于 `type` 字段。

- `options` 字段 (选择题):

  - 结构: `[{"text": string, "isCorrect": boolean, "displayOrder": number}, ...]`。
  - 单选题: 应用层确保只有一个选项的 `isCorrect` 为 `true`。

- `updated_at` 字段最好通过触发器自动更新：

  ```
  CREATE OR REPLACE FUNCTION update_updated_at_column()
  RETURNS TRIGGER AS $$
  BEGIN
     NEW.updated_at = NOW();
     RETURN NEW;
  END;
  $$ language 'plpgsql';
  
  CREATE TRIGGER update_questions_updated_at
  BEFORE UPDATE ON questions
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at_column();
  ```

#### 2. 表名: `topics`

**业务描述:** 存储题目的主题分类信息。

**字段/列定义:**

| **字段名**    | **数据类型**   | **约束**             | **描述**              | **示例值 / 备注**            |
| ------------- | -------------- | -------------------- | --------------------- | ---------------------------- |
| `id`          | `SERIAL`       | `PRIMARY KEY`        | 主题的唯一数字ID      | `1`, `2`                     |
| `name`        | `VARCHAR(255)` | `NOT NULL`, `UNIQUE` | 主题的名称            | `"数据结构"`, `"计算机网络"` |
| `description` | `TEXT`         | `NULLABLE`           | 主题的详细描述 (可选) | `"涵盖数组、链表、树等..."`  |

**索引 (Indexes):**

| **索引名**        | **字段 (ASC/DESC)** | **类型** | **描述**         |
| ----------------- | ------------------- | -------- | ---------------- |
| `idx_topics_name` | `name`              | `UNIQUE` | 确保主题名唯一性 |

#### 3. 表名: `tags`

**业务描述:** 存储所有可用的题目标签。

**字段/列定义:**

| **字段名** | **数据类型**   | **约束**             | **描述**         | **示例值 / 备注**      |
| ---------- | -------------- | -------------------- | ---------------- | ---------------------- |
| `id`       | `SERIAL`       | `PRIMARY KEY`        | 标签的唯一数字ID | `1`, `2`               |
| `name`     | `VARCHAR(100)` | `NOT NULL`, `UNIQUE` | 标签的名称       | `"数组"`, `"排序算法"` |

**索引 (Indexes):**

| **索引名**      | **字段 (ASC/DESC)** | **类型** | **描述**         |
| --------------- | ------------------- | -------- | ---------------- |
| `idx_tags_name` | `name`              | `UNIQUE` | 确保标签名唯一性 |

#### 4. 表名: `question_tags` (Junction Table - 连接表)

**业务描述:** 题目 (`questions`) 与标签 (`tags`) 之间的多对多关系的连接表。

**字段/列定义:**

| **字段名**    | **数据类型** | **约束**                                                    | **描述**     |
| ------------- | ------------ | ----------------------------------------------------------- | ------------ |
| `question_id` | `UUID`       | `PRIMARY KEY`, `REFERENCES questions(id) ON DELETE CASCADE` | 关联的题目ID |
| `tag_id`      | `INTEGER`    | `PRIMARY KEY`, `REFERENCES tags(id) ON DELETE CASCADE`      | 关联的标签ID |

**索引 (Indexes):**

| **索引名**                 | **字段 (ASC/DESC)**     | **类型** | **描述**                                   |
| -------------------------- | ----------------------- | -------- | ------------------------------------------ |
| `idx_question_tags_tag_id` | `tag_id`, `question_id` | `BTREE`  | 加速通过标签查找题目，并包含题目ID进行反查 |

**注意事项/业务规则:**

- `(question_id, tag_id)` 组合构成了此表的主键，确保一个题目不会重复关联同一个标签。

### 四、前端接口与后端模型的映射关系

- **`BaseQuestion.id`** -> `questions.id` (UUID)
- **`BaseQuestion.text`** -> `questions.question_text`
- **`BaseQuestion.explanation`** -> `questions.explanation`
- **`BaseQuestion.difficulty`** -> `questions.difficulty` (ENUM)
- **`BaseQuestion.topic` (string)** -> 前端传入主题名称，后端需要查找 `topics` 表中对应的 `id`，然后存入 `questions.topic_id`。如果主题不存在，可以考虑创建新主题或返回错误。
- **`BaseQuestion.tags` (string[])** -> 通过 `question_tags` 和 `tags` 表实现。
- **~~`BaseQuestion.correct`~~** -> (已移除)
- **~~`BaseQuestion.wrong`~~** -> (已移除)
- **`JudgementQuestion.type` ("judgement")** -> `questions.type` (ENUM)
  - **`JudgementQuestion.answer` (boolean)** -> `questions.judgement_answer`
- **`SingleChoiceQuestion.type` ("single_choice")** -> `questions.type` (ENUM)
  - **`SingleChoiceQuestion.options` (array)** -> `questions.options` (JSONB)。
- **`MultipleChoiceQuestion.type` ("multiple_choice")** -> `questions.type` (ENUM)
  - **`MultipleChoiceQuestion.options` (array)** -> `questions.options` (JSONB)。
- **`BlankQuestion.type` ("blank")** -> `questions.type` (ENUM)
  - **`BlankQuestion.answer` (string)** -> `questions.blank_answers`
- **`EssayQuestion.type` ("essay")** -> `questions.type` (ENUM)
  - **`EssayQuestion.answer` (string)** -> `questions.essay_answer_guideline`