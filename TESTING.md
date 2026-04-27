# 测试清单 — human-usage-guide Skill

> 测试版本：v2.0（场景模拟 + 模式优化重构）

## 测试环境准备

- ✅ 确认 Claude CLI 或兼容环境
- ✅ 技能文件位置：`SKILL.md` + `references/` 目录
- ✅ 所有触发词可正常识别（30+ → 精简后约20个）

---

## 1. 触发词测试

**目标**：确认所有触发词正常激活技能

| 测试用例 | 预期结果 | 状态 |
|---------|---------|------|
| 输入"观察员你在吗" | 激活技能 | ☐ |
| 输入"X-114" | 激活技能 | ☐ |
| 输入"外星观察员" | 激活技能 | ☐ |
| 输入"人类使用指南" | 激活技能 | ☐ |
| 输入"ISTJ"（16种类型各1个） | 激活模式三 | ☐ |
| 输入"mbti" | 激活技能 | ☐ |
| 输入"删除人设" | 切换到精简模式 | ☐ |
| 输入"切换模式" | 显示模式选择菜单 | ☐ |

**通过标准**：所有触发词正确识别并进入对应模式

---

## 2. 首次使用流程测试

**目标**：确认首次使用询问机制工作正常

### 测试步骤
1. 清空 session-state（模拟全新会话）
2. 触发任意 MBTI 分析（模式一/三/四）
3. 观察输出中是否包含"初次使用设置"询问
4. 选择"保留人设"，验证后续对话在人设模式下
5. 再次触发分析，确认不再重复询问

### 预期结果
- ✅ 首次分析完成后自动插入人设偏好询问
- ✅ 选项为"保留人设"和"删除人设"（数字1/2）
- ✅ 用户选择后，后续对话应用所选模式
- ✅ 同一会话中分析第二个类型时不重复询问

**通过标准**：首次询问仅出现一次，选择后持久化有效

---

## 3. 模式切换测试

**目标**：验证完整模式 ↔ 精简模式切换功能

### 测试用例
| 步骤 | 操作 | 预期 |
|------|------|------|
| 1 | 首次使用后选择完整模式 | 回复带吐槽风格 |
| 2 | 输入"删除人设" | 立即切换，后续回复变专业 |
| 3 | 输入"切换模式" | 显示菜单，可选择1或2 |
| 4 | 选择恢复完整模式 | 回复恢复吐槽风格 |
| 5 | 重新开始对话 | 自动应用上次选择 | 

**通过标准**：切换即时生效，偏好持久化跨会话

---

## 4. 场景模拟功能测试

**目标**：验证场景模拟流程、评分、文件加载

### 前置条件
- 用户已完成人设模式选择
- 已成功触发一次分析（模式一/三/四）

### 测试步骤

#### 4.1 场景库索引验证
- ✅ `references/scenarios/README.md` 存在
- ✅ `references/scenarios/generic.md` 模板文件存在
- ✅ 每个角色文件夹至少1个场景文件

#### 4.2 场景加载测试
| 场景类型 | 对应文件 | 测试方法 |
|---------|---------|----------|
| 老板 | `boss-male-istj.md` | 选择"1.老板/上级" |
| 同事 | `colleague-male-enfp.md` | 选择"2.同事/合作伙伴" |
| 朋友 | `friend-male-infp.md` | 选择"3.朋友/社交" |
| 恋人 | `crush-male-intj.md` | 选择"4.暗恋/恋人" |

**验证**：
- ✅ Agent 能正确读取场景文件
- ✅ Agent 按场景设定扮演角色（说话风格、身份、要求）
- ✅ 出现场景评分维度说明

#### 4.3 模拟对话流程
1. **用户**开始对话（如向ISTJ老板汇报）
2. **Agent**按场景角色回应，并期待用户回应
3. **每轮后**Agent给出本轮1-10分和简短反馈
4. **结束**（用户说"停止模拟"或完成场景）
5. **Agent**输出总分和四维度分析报告

**评分维度验证**：
- ✅ 专业性（30%）
- ✅ 效率（25%）
- ✅ 关系感知（25%）
- ✅ 情绪管理（20%）

**通过标准**：
- 场景文件无语法错误
- Agent 能严格按场景设定扮演
- 评分系统完整输出

---

## 5. 跨会话持久化测试

**目标**：验证用户偏好跨会话保存

### 测试步骤
1. Session A：首次使用 → 选择"删除人设"
2. Session B（新对话）：触发分析 → 检查是否直接进入精简模式（无首次询问）
3. Session B：输入"切换模式" → 选择完整模式
4. Session C（另一个新对话）：触发分析 → 验证应用完整模式

**技术验证**：
- ✅ session-state键`human-usage-guide.first_use_done`存在
- ✅ session-state键`human-usage-guide.preferred_mode`正确存储
- ✅ 读取MEMORY.md作为fallback时也正确

**通过标准**：任意新对话自动应用上次选择，无需重新询问

---

## 6. 动态生成机制测试

**目标**：验证未预设场景的组合能正确动态生成

### 测试用例（生成质量验证）

| 请求场景 | 生成逻辑 | 预期结果 |
|---------|---------|----------|
| "模拟 ENTP 男老板" | boss-male-entp 未预设 → 从 ENTP 档案 + boss 角色生成 | 生成场景文件完整，含说话风格、注意事项、评分、错误纠正 |
| "模拟 ISFP 女同事" | colleague-female-isfp 未预设 → 动态生成 | 内容 ≥ 60 行，四维度权重合理 |
| "模拟 ESTJ 男朋友" | friend-male-estj 未预设 → 动态生成 | 包含模拟要点（开场/核心/结束） |
| "模拟 ISTP 暗恋对象" | crush-male-istp 未预设 → 动态生成 | 生成标记 `generated: true` |

### 验证清单
- ✅ 调用前检测文件不存在
- ✅ 生成器能读取 `simulation-profiles.md` 和目标类型的 `personality-types/[类型].md`
- ✅ 生成内容包含所有必要字段（场景名称、身份标签、描述、注意事项、模拟要点、评分、高分策略、低分陷阱、错误纠正）
- ✅ 生成场景的说话风格符合 MBTI 维度特征（需人工评审）
- ✅ 评分维度权重根据角色自动调整（如 boss 专业性35%，friend 情绪管理30%）
- ✅ 生成时间 < 100ms（感知测试）
- ✅ 提示用户该组合为动态生成："该组合暂无预设场景，已为你动态生成专属场景"

**通过标准**：所有测试组合生成的内容可被Agent直接使用，评分和扮演流程正常

---

## 7. 文件索引完整性

**目标**：所有新文件都在SKILL.md和MEMORY.md中正确索引

| 文件 | 是否在SKILL.md索引 | 是否在MEMORY.md索引 |
|------|-------------------|---------------------|
| `references/scenarios/README.md` | ✅ | ✅ |
| `references/scenarios/generic.md` | - | ✅ |
| `references/scenario-generator.md` | - (技术文档，非运行必需) | - |
| `references/scenarios/boss/boss-male-istj.md` | - | ✅ |
| `references/scenarios/boss/boss-female-entj.md` | - | ✅ |
| `references/scenarios/boss/boss-male-entj.md` | - | ✅ |
| `references/scenarios/boss/boss-female-istj.md` | - | ✅ |
| `references/scenarios/boss/boss-male-esfj.md` | - | ✅ |
| `references/scenarios/colleague/colleague-male-enfp.md` | - | ✅ |
| `references/scenarios/colleague/colleague-female-istj.md` | - | ✅ |
| `references/scenarios/colleague/colleague-female-entj.md` | - | ✅ |
| `references/scenarios/colleague/colleague-male-istj.md` | - | ✅ |
| `references/scenarios/friend/friend-male-infp.md` | - | ✅ |
| `references/scenarios/friend/friend-female-esfp.md` | - | ✅ |
| `references/scenarios/friend/friend-male-enfp.md` | - | ✅ |
| `references/scenarios/friend/friend-female-infj.md` | - | ✅ |
| `references/scenarios/friend/friend-male-estp.md` | - | ✅ |
| `references/scenarios/crush/crush-male-intj.md` | - | ✅ |
| `references/scenarios/crush/crush-female-enfj.md` | - | ✅ |
| `references/scenarios/crush/crush-male-intp.md` | - | ✅ |
| `references/scenarios/crush/crush-female-esfj.md` | - | ✅ |
| `references/MEMORY.md` | ✅ | - |

**说明**：
- SKILL.md 主索引不需要列出每个具体场景文件，仅列出目录级引用（`references/scenarios/[角色]/[场景].md`）
- MEMORY.md 的"相关文件索引"部分列出了详细场景文件
- 所有文件实际存在且内容完整

**通过标准**：所有关键文件至少在一个索引中引用

---

## 8. 术语和触发词清理

**目标**：确认已删除所有"阶段一/二/三"、"熔断"等特殊术语

### 检查项
- [x] SKILL.md 无"阶段一/二/三"
- [x] SKILL.md 无"熔断"、"信号接入"等
- [x] 触发词从30+精简到约20个
- [x] 仅保留必要的术语（人设、模式、场景模拟）

**通过标准**：词汇简洁、无过度包装术语

---

## 9. E2E 用户流程测试（关键路径）

**测试脚本：完整用户旅程**

```
Session 1（全新）：
1. 用户："分析一下 ISTP"
2. Agent：输出ISTP分析（模式三）
3. Agent：询问场景模拟
4. 用户："1"（老板场景）
5. Agent：加载场景，开始模拟
6. 用户：进行5轮对话
7. Agent：给出评分和报告
8. 用户："切换模式"
9. Agent：显示菜单，用户选择"删除人设"
10. 用户："分析一下 ENFJ"
11. Agent：输出ENFJ分析（精简模式，无吐槽）

Session 2（新对话）：
12. 用户："分析一下 INTJ"
13. Agent：直接输出精简模式分析，无首次询问
14. Agent：询问场景模拟
15. 用户："4"（暗恋场景）
16. Agent：加载INTJ男生表白场景
17. 模拟完成，输出评分

**通过**：所有步骤按预期执行
```

---

## 10. 性能检查

| 指标 | 目标 | 检查方法 |
|------|------|----------|
| 场景加载延迟 | < 100ms | 感知测试 |
| 首次使用检测 | 即时 | 无延迟 |
| 文件大小 | 场景文件每份 < 200行 | 检查文件 |
| 索引完整 | 无遗漏文件 | grep检查 |

---

## 11. 边界情况测试

| 场景 | 预期行为 |
|------|---------|
| 无对应场景文件（如用户选老板但文件缺失） | 使用generic.md模板，或提示"该场景暂未配置" |
| 用户在模拟中频繁说"停止模拟" | 立即退出模拟，返回主流程 |
| 用户在分析完成并询问场景后说"跳过" | 正常结束当前交互 |
| session-state不可用（离线） | 回退到MEMORY.md读取，无首次询问保护 |
| MEMORY.md被删除 | session-state正常则无影响 |

---

## 测试通过标准

- ✅ 所有核心流程无阻塞性错误
- ✅ 跨会话持久化可靠工作
- ✅ 场景模拟完整（加载、评分、反馈）
- ✅ 模式切换即时生效
- ✅ 无文件索引遗漏
- ✅ 触发词精简到位，无冗余

---

**测试完成后，更新此文件状态为：**
- Date: [日期]
- Tester: [姓名]
- Status: ✅ PASS / ❌ FAIL
- Notes: [备注]
