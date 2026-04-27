# 场景模拟库索引

> 外星观察员 X-114 编制：针对不同角色、性别、身份的沉浸式场景模拟系统

## 概述

本目录提供预设的社交场景模拟训练，帮助用户在各种真实情境下练习与不同 MBTI 类型的人进行有效沟通。

### 设计理念

- **角色叠加**：每个场景 = 特定MBTI类型 + 特定社会身份（老板/同事/朋友/恋人）
- **实践导向**：不只是理论，而是可实际演练的对话场景
- **即时反馈**：每轮对话后给出表现评分和改进建议
- **结构化评估**：基于专业性、效率、关系感知、情绪管理四个维度

## 目录结构

```
scenarios/
├── README.md                    # 本文件
├── generic.md                   # 场景模板（所有场景的基类）
├── boss/                        # 老板/上级场景
│   ├── boss-male-istj.md        # ISTJ男老板
│   ├── boss-female-entj.md      # ENTJ女老板
│   ├── boss-male-entj.md        # ENTJ男老板
│   ├── boss-female-istj.md      # ISTJ女老板
│   ├── boss-male-esfj.md        # ESFJ男老板
│   └── boss-universal.md        # 通用老板场景（不指定类型）
├── colleague/                   # 同事/合作伙伴场景
│   ├── colleague-male-enfp.md   # ENFP男同事
│   ├── colleague-female-istj.md # ISTJ女同事
│   ├── colleague-female-entj.md # ENTJ女同事
│   ├── colleague-male-istj.md   # ISTJ男同事
│   └── colleague-universal.md   # 通用同事场景
├── friend/                      # 朋友/社交场景
│   ├── friend-male-infp.md      # INFP男朋友
│   ├── friend-female-esfp.md    # ESFP女朋友
│   ├── friend-male-enfp.md      # ENFP男朋友
│   ├── friend-female-infj.md    # INFJ女朋友
│   ├── friend-male-estp.md      # ESTP男朋友
│   └── friend-universal.md      # 通用朋友场景
├── crush/                       # 暗恋/恋爱场景
│   ├── crush-male-intj.md       # INTJ男生
│   ├── crush-female-enfj.md     # ENFJ女生
│   ├── crush-male-intp.md       # INTP男生
│   ├── crush-female-esfj.md     # ESFJ女生
│   ├── crush-male-istp.md       # ISTP男生（预留）
│   └── crush-universal.md       # 通用暗恋场景
└── generic.md                   # 场景模板（基类）
```

## 命名规范

文件名格式：`[角色]-[性别]-[类型].md`

- **角色**：boss / colleague / friend / crush / 等
- **性别**：male / female / neutral / 等（可选）
- **类型**：MBTI类型（如istj、entj）或 universal

示例：
- `boss-male-istj.md` → ISTJ男老板
- `crush-female-enfj.md` → ENFJ暗恋女生
- `colleague-universal.md` → 通用同事场景（不指定人格）

## 使用流程

1. 用户完成 MBTI 类型分析后（模式一/三/四）
2. Skill 主动询问："需要模拟实际场景吗？"
3. 用户选择身份类型（老板/同事/朋友/恋人）
4. Skill 加载对应场景文件
5. 用户开始对话，Agent 按场景设定扮演角色
6. 每轮对话后，Agent 给出本轮评分和反馈
7. 对话结束后，给出总分和详细改进建议

## 场景文件格式

所有场景文件必须符合 `generic.md` 定义的模板结构，包含：

- 元数据头（场景名称、MBTI类型、身份标签）
- 场景描述
- 人格特征叠加身份角色的表现特点
- 注意事项
- 模拟要点（开场/核心/结束）
- 评分维度（四个维度+权重）
- 高分策略和低分陷阱
- 常见错误与纠正

## 已实现的场景清单

### Boss（老板/上级）[5个]
- ✅ `boss-male-istj.md` - ISTJ男老板（汇报工作失误）
- ✅ `boss-female-entj.md` - ENTJ女老板（争取资源）
- ✅ `boss-male-entj.md` - ENTJ男老板（战略创新提案）
- ✅ `boss-female-istj.md` - ISTJ女老板（远程办公申请）
- ✅ `boss-male-esfj.md` - ESFJ男老板（加薪/晋升申请）

### Colleague（同事/合作伙伴）[4个]
- ✅ `colleague-male-enfp.md` - ENFP男同事（协商延期交付）
- ✅ `colleague-female-istj.md` - ISTJ女同事（工作交接）
- ✅ `colleague-female-entj.md` - ENTJ女同事（项目主导权争夺）
- ✅ `colleague-male-istj.md` - ISTJ男同事（流程优化改革）

### Friend（朋友/社交）[5个]
- ✅ `friend-male-infp.md` - INFP男朋友（情感支持请求）
- ✅ `friend-female-esfp.md` - ESFP女朋友（拒绝邀约）
- ✅ `friend-male-enfp.md` - ENFP男朋友（督促备考）
- ✅ `friend-female-infj.md` - INFJ女朋友（倾诉职业倦怠）
- ✅ `friend-male-estp.md` - ESTP男朋友（拒绝冒险活动）

### Crush（暗恋/恋人）[5个]
- ✅ `crush-male-intj.md` - INTJ男生（表白场景）
- ✅ `crush-female-enfj.md` - ENFJ女生（表达好感）
- ✅ `crush-male-intp.md` - INTP男生（表白场景）
- ✅ `crush-female-esfj.md` - ESFJ女生（表达好感）
- ⏳ `crush-male-istp.md` - ISTP男生（预留扩展）

**总计：19个预设场景**（每类至少4个，覆盖高频MBTI类型和情境）

## 扩展新场景

如需添加新场景，请遵循以下步骤：

1. 选择角色类别（boss/colleague/friend/crush/其他）
2. 确定MBTI类型和性别
3. 复制 `generic.md` 为模板
4. 填充具体内容（参考现有场景示例）
5. 在 `SKILL.md` 的 references 索引中更新
6. 测试场景加载和模拟流程

## 评分系统说明

每个场景使用统一的四维度评分：

| 维度 | 满分 | 考察要点 | 高分特征 |
|------|------|----------|----------|
| **专业性** | 30 | 准备充分度、信息准确性、逻辑清晰度 | 数据详实、有备而来 |
| **效率** | 25 | 简洁性、直奔主题、时间管理 | 不啰嗦、层次分明 |
| **关系感知** | 25 | 身份边界、措辞得体度、礼仪合规 | 懂得上下级/平级界限 |
| **情绪管理** | 20 | 压力下冷静度、应对意外能力 | 沉着、不失原则 |

总分计算公式：(专业性×0.3 + 效率×0.25 + 关系感知×0.25 + 情绪管理×0.2) × 10

## 注意事项

- ⚠️ 场景模拟仅在用户明确同意后启动
- ⚠️ 每次模拟必须询问用户是否继续
- ⚠️ 提供"停止模拟"选项，随时退出
- ⚠️ 评分和纠正应在模拟结束后进行，避免打断对话流

---

## 相关文件

- `SKILL.md` - 主技能定义，包含场景模拟触发逻辑
- `references/skill-meta.md` - Skill元数据和首次使用说明
- `references/simulation-profiles.md` - 16种人格类型档案（非场景，供参考）
