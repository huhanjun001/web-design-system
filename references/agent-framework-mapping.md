# Agent框架映射：设计流程系统的底层架构

本文档解释了 `website-design-workflow-system` 如何映射到AI Agent框架的五个共性层次，以及每个层次在Hermes Agent实现中的具体约束和应对策略。

---

## 五层映射总图

```
Agent框架层         设计流程阶段          核心机制                Hermes实现
─────────────────────────────────────────────────────────────────────────
🎯 进化层          阶段7 运营反馈        技能结晶/跨项目学习     skill_manage
    │
🧠 记忆层          全流程贯通            共享文件系统/决策结构化  /tmp/memory/
    │
🤔 决策层          阶段2/3/5             多分身交叉验证/条件分支  delegate_task
    │
⚡ 执行层          阶段4/6               工具调用/目录隔离        terminal/file
    │
👁️ 感知层          阶段1                 5维度提问/反需求验证     clarify对话
    │
🧠 LLM引擎         ── 支撑所有层 ──      推理/规划/反思          模型能力
```

---

## 1. 感知层：输入接收与处理

### 映射到设计流程
- **阶段1** 需求发现
- 输入：用户自然语言 → 5维度提问 → 结构化需求

### Hermes Agent约束
| 约束 | 影响 | 对策 |
|:----|:----|:----|
| 无多模态感知 | 用户发截图/参考站无法自动分析 | 使用browser/terminal手动抓取 |
| 无矛盾检测 | 用户说矛盾需求无法自动发现 | 主Agent手动做反需求验证 |
| 单通道输入 | 只依赖用户主动描述 | 主动扫描环境（项目目录/已有代码） |

### 实现要点
- 使用 `clarify` 工具进行结构化提问
- 不依赖子Agent感知——阶段1由主Agent亲自完成
- 反需求验证 = 感知层的"异常检测"

---

## 2. 执行层：工具调用与操作

### 映射到设计流程
- **阶段4** 代码+设计
- **阶段6** 上线部署
- 工具：terminal / file / browser / git

### Hermes Agent约束
| 约束 | 影响 | 对策 |
|:----|:----|:----|
| 🔴 **toolsets必须显式配置** | 子Agent可能没有所需工具 | 每个delegate_task明确标注toolsets |
| 🔴 **子Agent的terminal隔离** | 各子Agentcwd不同 | context中标注工作目录 |
| 🔴 **执行结果不可验证** | 子Agent说"完成了"可能是幻觉 | 要求返回可验证凭证（路径/状态码/URL） |
| 🟡 browser需要--no-sandbox | 容器中Chrome不可用 | 优先用curl+terminal |
| 🟡 无操作回滚 | 子Agent写错文件无法撤销 | 主Agent在启动前备份关键文件 |

### 验证凭证要求
| 任务类型 | 当前返回（不够） | 改进后要求（够） |
|:--------|:---------------|:----------------|
| 竞品分析 | "我分析了竞品A" | `截图路径:/tmp/screenshots/a.png` |
| 代码实现 | "Header组件已完成" | `文件路径:src/components/Header.tsx` |
| 质量检查 | "链接都正常" | `扫描报告:所有链接返回200` |
| 部署 | "部署成功" | `Vercel返回URL:https://xxx.vercel.app` |

---

## 3. 决策层：规划推理与判断

### 映射到设计流程
- **阶段2** 竞品分析（3分身+交叉验证+对标决策）
- **阶段3** 方案决策（3分身提案+交叉评分+平局裁决+冻结门禁）
- **阶段5** 质量检查（5分身检查+交叉评分+条件分支）

### Hermes Agent约束
| 约束 | 影响 | 对策 |
|:----|:----|:----|
| 🔴 **子Agent无记忆** | 每个分身是"金鱼"——7秒记忆 | 依赖主Agent通过context投喂 |
| 🔴 **context一次性** | 启动后不能修改 | 通过共享文件系统实现动态更新 |
| 🔴 **context容量有限** | 全量信息可能超限 | 只传索引（路径），不传内容 |
| 🟡 **评分标准漂移** | 不同分身打分的尺度不同 | 注入评分锚点示例 |
| 🟡 **平局无裁决** | 评分差距大时差评被淹没 | 极差≥4分必须讨论修正 |

### 决策质量保障机制
```
双阈值判定：
  平均分 ≥ 5分 + 极差 < 4分 = ✅ 通过
  平均分 ≥ 5分 + 极差 ≥ 4分 = ⚠️ 讨论修正
  平均分 < 5分               = 🔴 修复循环（最多3轮）
```

### 记忆共享策略：共享文件系统

**原则：context只传索引，不传内容**

```
旧方式（全量投喂）：
  context = "方案B: 2000字... 方案C: 2000字..."
  → 子Agent context用量 > 4000字 → 易超限

新方式（文件投喂）：
  context = "方案路径: /tmp/memory/phase3/plan_b.md"
  → 子Agent context用量 < 200字 → 安全
  → 通过 read_file 按需读取内容
```

```python
# 正确做法
tasks = [
    {
        "goal": "评分技术方案和设计方案",
        "context": "评分指令：满分10分，<5=修复...\n"
                   "方案路径：/tmp/memory/phase3/plan_tech.md\n"
                   "         /tmp/memory/phase3/plan_design.md\n"
                   "用 read_file 读取后评分",
        "toolsets": ["file", "terminal"]
    }
]
```

### 条件分支设计

```
质量检查完成 → 检查交叉评分 → 4条路径：
  ├── ✅ 全部≥5分且极差<4  → 阶段6(上线部署)
  ├── ⚠️ 全部≥5分但极差≥4  → 讨论修正→重评(1轮)
  ├── 🔴 部分<5分(实现问题) → 阶段4(修复代码)
  └── 🔴 部分<5分(方案问题) → 阶段3(修改方案)
```

---

## 4. 记忆层：存储与检索

### 映射到设计流程
- **L1工作记忆**：`/tmp/memory/{project_id}/` — session内共享
- **L2项目记忆**：项目目录下的 `REQUIREMENTS.md` / `DECISION.md` 等 — 跨session
- **L3技能记忆**：Hermes Skill系统 — 跨项目永久

### Hermes Agent约束
| 约束 | 影响 | 对策 |
|:----|:----|:----|
| 🔴 **子Agent无记忆** | 每个分身独立session | L1共享文件系统作为"外脑" |
| 🟡 **无向量索引** | 大量文档无法语义搜索 | 用结构化JSON替代自然语言 |
| 🟡 **无记忆衰减** | 决策理由随时间失效 | 在结构中记录"revisit_at"字段 |

### 结构化决策记录格式

```json
{
  "decision_id": "D20260524-001",
  "phase": 3,
  "topic": "是否增加用户注册功能",
  "options": [
    {"name": "做", "proposer": "产品分身", "score_avg": 6.5},
    {"name": "不做", "proposer": "技术分身", "score_avg": 8.0}
  ],
  "final_decision": "不做",
  "reason": "MVP阶段聚焦核心功能，注册增加摩擦",
  "recorded_in": "REQUIREMENTS.md#P3",
  "revisit_at": "v2.0",
  "cross_validation": {
    "product_score": 5,
    "tech_score": 8,
    "design_score": 7,
    "range": 3
  }
}
```

### 决策理由存储建议
每做出一个关键决策，主Agent应同时记录三件事：
1. **选择了什么**（写在DECISION.md）
2. **为什么选**（决策理由，写在结构化JSON中）
3. **被否决的方案**（以后可能用，写在"被否决方案.md"中）

---

## 5. 进化层：学习与改进

### 映射到设计流程
- **阶段7** 运营反馈 → 回到阶段1迭代
- **项目结束时** 技能结晶

### Hermes Agent约束
| 约束 | 影响 | 对策 |
|:----|:----|:----|
| ❌ **无自动结晶** | 踩过的坑下个项目还得踩 | 项目结束时手动执行skill_manage |
| 🟡 **跨项目学习弱** | Toolbox的教训不会自动迁移到新项目 | 结晶为skill后通过加载技能复用 |

### 技能结晶流程

```python
def crystallize_skills(project_experiences):
    """
    项目结束时调用，将可复用的经验结晶为skill
    """
    for exp in project_experiences:
        if exp.is_reusable:
            skill_manage(action="create",
                name=f"lesson-{exp.id}",
                content=f"## 问题\n{exp.problem}\n"
                       f"## 根因\n{exp.root_cause}\n"
                       f"## 解决方案\n{exp.solution}"
            )
```

### AI Toolbox项目中已结晶的经验
| 经验 | 结晶位置 | 下个项目不会再踩 |
|:----|:--------|:---------------|
| Tailwind v4缺@tailwindcss/postcss | website-design-workflow-system 坑点 | ✅ |
| body用hex值不用CSS变量 | website-design-workflow-system 坑点 | ✅ |
| browser工具容器不可用 | website-design-workflow-system toolsets | ✅ |
| 大哥不能买创业板 | memory | ✅ |

---

## 6. 反幻觉机制

子Agent有"取悦"主Agent的倾向，可能编造分析结果。必须在context中加入提示：

```
## 反幻觉提示（注入每个子Agent的context）
1. 如果你无法获取真实数据，如实报告"无法获取"，不要编造
2. 每个结论必须附上可验证的来源（URL/文件路径/截图）
3. 如果你不确定，说"不确定"，不要说"可能是"
4. 不要为了完成任务而编造数据——诚实比"完成"更重要
```

---

## 7. 调用成本估算

### delegate_task成本公式
```
每次delegate_task调用成本 ≈ 
  input_tokens × (context长度 + 子Agent推理) + output_tokens × 回复长度

实际示例（以deepseek-v4计）：
  阶段2: 3分身 × (500 input + 200 output) = 1500 + 600 tokens
  阶段3: 3分身 × (500 + 300) + 3评分 × (300 + 100) = 2400 + 1200 tokens
  阶段5: 5分身 × (400 + 250) + 5评分 × (300 + 100) = 3500 + 1750 tokens

总估算：中型网站约 7400 input + 3550 output tokens ≈ 10-30次LLM调用
```

### 裁剪建议
| 项目大小 | 分身数量 | 预估调用次数 | 适用场景 |
|:--------|:--------|:-----------|:--------|
| 小型（1-3页） | 1-2 | 5-10次 | 落地页 |
| 中型（3-10页） | 3-5 | 10-20次 | 工具站/品牌站 |
| 大型（10+页） | 5+ | 20-50次 | SAAS/电商 |
