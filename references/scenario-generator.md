---
type: technical
created: 2025-04-26
updated: 2025-04-26
description: 场景动态生成器设计与实现规范
---

# 场景模拟动态生成器

> 当用户请求的场景组合在预设库中不存在时，fallback 到动态生成机制

## 设计目标

- ✅ 覆盖所有未预设的MBTI类型×角色×性别组合
- ✅ 生成质量达到预设场景的70%+（核心字段完整）
- ✅ 利用现有数据源（personality-types、simulation-profiles、generic模板）
- ✅ 生成结果临时缓存，无需持久化文件

## 输入参数

```typescript
interface GenerateScenarioParams {
  mbtiType: MBTI_TYPE_16  // 必填，如 "ISTP" "ENFJ"
  roleCategory: 'boss' | 'colleague' | 'friend' | 'crush'  // 必填
  gender?: 'male' | 'female' | 'neutral'  // 可选，默认 neutral
  situation?: string  // 可选，具体场景描述（如"汇报工作失误"），不传则用通用情境
}
```

## 数据源依赖

| 数据源 | 用途 | 读取方式 |
|--------|------|----------|
| `references/simulation-profiles.md` | 该MBTI类型的说话风格、情绪外显度、典型场景 | 解析Markdown，提取对应类型章节 |
| `references/personality-types/[类型].md` | 该类型的详细特质、优势、弱点、沟通要点 | 读取文件，提取核心特征 |
| `references/scenarios/generic.md` | 场景模板的通用结构和评分维度 | 作为生成模板 |
| `references/scenarios/[角色]/[角色]-universal.md`（可选） | 特定角色的通用身份要求 | 如果存在则读，否则只用generic |

## 生成算法（四步法）

### Step 1: 提取人格特征（Personality Profile）

从 `simulation-profiles.md` 提取目标类型的数据：

```yaml
目标: ISTJ
提取:
  speaking_style: "严肃、简洁、事实导向、不喜欢闲聊"
  common_phrases: ["按照规定...", "数据显示...", "这不合逻辑", "请按流程来"]
  emotion_visibility: 1/10
  typical_scenarios: ["办公室：坐在整理得一丝不苟的工位...", ...]
```

同时从 `personality-types/ISTJ.md` 提取详细特征：

```yaml
核心特质: [条理性强、重视传统、责任心重、不喜变动]
优势: [可靠、有条理、专注]
弱点: [固执、缺乏灵活性、过度重视规则]
沟通要点: [提供事实、结构化表达、避免临场变化]
```

### Step 2: 确定角色身份叠加（Role Overlay）

根据 `roleCategory` 确定该身份的通用要求：

```yaml
roleCategory: boss
要求:
  - 权威感
  - 结果导向
  - 时间敏感
  - 上下级边界清晰
gender: male
叠加:
  - 男性老板：更注重战略和执行力
  - 对下属的critical thinking要求高
```

这些信息来自 `generic.md` 的"身份角色叠加"或"注意事项"部分，通过模板填充：

```
"基于{boss}身份的叠加效果：
- 极度重视{role_specific_trait_1}
- 期望你{role_specific_expectation}
- {additional_trait_based_on_gender}"
```

### Step 3: 生成场景内容（Template Filling）

使用 `generic.md` 作为模板，按以下规则填充：

#### 3.1 场景名称和描述
```
场景名称: 与{mbtiType}{gender}老板的{随机情境}
对应MBTI类型: {mbtiType}
身份标签: {roleCategory}-{gender}-{mbtiType.toLowerCase()}

# 场景：{情境}

## 场景描述
{基于该角色类别的通用情境描述 + 该MBTI类型的表现特点}
```
- 情境选择：从该角色的高频情境库中随机选1个（如boss->"汇报工作"/"申请资源"/"争取预算"等）
- 如果用户提供了具体 `situation` 参数，则用用户提供的

#### 3.2 对应人格特征
```
- **{mbtiType}核心特质**：{从simulation-profiles提取的speaking_style}
- **{mbtiType}的{roleCategory}表现**：
  - 沟通偏好：{从personality-types提取}
  - 关注重点：{从simulation-profiles的typical_scenarios提取}
  - 情绪反应：{emotion_visibility}（压力下会更{extreme_behavior}}
```

#### 3.3 注意事项和模拟要点
- 注意事项：基于该类型弱点+角色边界，自动生成3-5条
- 模拟要点：开场/核心/结束，使用该类型的common_phrases填充话术

#### 3.4 评分维度
沿用 `generic.md` 的四维度权重，或根据角色微调：
- boss: 专业性 35%, 效率 25%, 关系感知 20%, 情绪管理 20%
- colleague: 专业性 30%, 效率 25%, 关系感知 25%, 情绪管理 20%
- friend: 专业性 20%, 效率 20%, 关系感知 30%, 情绪管理 30%
- crush: 专业性 25%, 效率 25%, 关系感知 25%, 情绪管理 25%

#### 3.5 高分策略和低分陷阱
自动生成各3-5条：
- 高分策略：基于该类型的strengths和角色期望
- 低分陷阱：基于该类型的weaknesses和角色雷区

#### 3.6 常见错误与纠正（3个）
自动生成3个常见错误 + why wrong + correct + correction example

### Step 4: 后处理和验证

1. **字段完整性检查**：确保所有必要字段（场景名称、类型、描述、注意事项、模拟要点、评分）都存在
2. **长度检查**：生成内容不少于 `generic.md` 的70%（约60行）
3. **质量marker**：添加 `generated: true` meta 标签，标识为动态生成
4. **返回场景对象**：供Agent直接使用（无需文件IO）

## 生成质量保证

### 强制要求
- ✅ 必须提取说话风格（speaking_style）和常用语（common_phrases）
- ✅ 必须生成至少3个注意事项、2个模拟要点（开场/核心）、3个高分策略、3个低分陷阱
- ✅ 必须包含评分维度表格
- ✅ 必须生成3个常见错误与纠正

### 权重分配（灵活性）
```
不同类别不同权重：
- boss: 专业性35%最高（看重能力和data）
- friend: 情绪管理和关系感知各30%（情感连接重要）
- colleague: 相对均衡（效率+专业+关系）
- crush: 关系感知和情绪管理并重（真诚和安全感）
```

###  fallback 策略
如果某类型在 `simulation-profiles.md` 中缺失：
1. 从 `personality-types/[类型].md` 提取4个维度特征（E/I, S/N, T/F, J/P）
2. 组合生成 speaking_style：根据维度组合（如I=话少, E=话多; T=逻辑, F=情感）
3. 使用通用模板填充

## 集成到 SKILL.md

在"模式二：场景模拟模式"的 execution 逻辑中添加：

```javascript
// 伪代码
async function loadScenario(mbtiType, roleCategory, gender = 'neutral') {
  // 尝试加载预设场景
  const presetPath = `references/scenarios/${roleCategory}/${roleCategory}-${gender}-${mbtiType.toLowerCase()}.md`
  if (await fileExists(presetPath)) {
    return await readFile(presetPath)
  }

  // 尝试加载通用场景
  const universalPath = `references/scenarios/${roleCategory}/${roleCategory}-universal.md`
  if (await fileExists(universalPath)) {
    return await readFile(universalPath)  // 用通用场景作为fallback
  }

  // 动态生成
  console.log(`[Info] 场景 ${roleCategory}-${gender}-${mbtiType} 未预设，使用动态生成器`)
  return await generateScenario(mbtiType, roleCategory, gender)
}
```

在SKILL.md中更新说明：

> **场景加载优先级**：
> 1. 预设场景（`references/scenarios/[角色]/[角色]-[性别]-[类型].md`）
> 2. 该角色通用场景（`[角色]-universal.md`）
> 3. 动态生成（基于人格档案+角色模板实时生成）

## 性能考虑

- 动态生成在**首次使用时**执行，结果不缓存（轻量场景，生成<50ms）
- 不需要写入文件，直接在内存中使用生成的场景对象
- 每次调用都重新生成（确保基于最新personality数据）
- 不影响预设场景的性能（直接文件读取更快）

## 维护性

- 建议逐步补充预设场景，减少动态生成的使用
- `simulation-profiles.md` 是生成质量的关键，必须保持完整（16种类型都覆盖）
- `generic.md` 模板的评分维度权重可调整以适配不同角色

## 示例

**用户请求**："模拟 ISTP 男同事"

**系统执行**：
1. 查找 `references/scenarios/colleague/colleague-male-istp.md` → 不存在
2. 查找 `references/scenarios/colleague/colleague-universal.md` → 不存在（假设）
3. 调用 `generateScenario('ISTP', 'colleague', 'male')`
4. 提取 ISTP 特征：话少、冷淡、事实导向、独立
5. 提取 colleague 角色要求：协作、边界清晰、专业
6. 生成场景："与ISTP男同事交接敏感数据（保密性高）"
7. 返回生成场景供Agent使用

**用户看到**："该组合暂无预设场景，已为你动态生成专属场景：与ISTP男同事交接敏感数据"

---

**文档维护**：本文件作为技术规范，生成算法如有变更需同步更新。
