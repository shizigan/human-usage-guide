---
name: human-usage-guide user preferences
type: configuration
---

# 用户偏好历史记录

> 此文件仅作为人类使用指南 skill 的用户偏好索引，用于跨会话恢复。

## 当前用户偏好 （供引用）

```yaml
# 此内容由 skill 自动维护，用户也可手动调整
preferred_mode: "full"  # 或 "lean"（删除人设）
first_use_completed: true/false  # 是否已完成首次人设选择
last_updated: "2025-04-26"  # 最后更新时间
next_simulation_prompt: true  # 是否主动询问场景模拟
```

## 说明

- **preferred_mode**：用户偏好模式
  - `"full"`：包含X-114人设的完整模式
  - `"lean"`：删除人设，仅保留功能
- **first_use_completed**：首次欢迎流程是否已完成
  - `true`：已选择，后续会话不再询问
  - `false`：首次使用，需要询问
- **next_simulation_prompt**：是否在分析后主动询问场景模拟
  - 默认为 `true`，用户可输入"不再询问"关闭（功能未实现，预留）

## 状态同步方式

1. **Primary**：Claude session-state（自动跨会话）
2. **Fallback**：读取此文件中的配置（当session-state不可用时）

## 示例用户配置

```yaml
preferred_mode: "lean"
first_use_completed: true
last_updated: "2025-04-26"
```

表示用户已选择精简模式，无需再询问。

---

**注意**：此文件为静态索引引用，实际状态优先从session-state读取。

## 相关文件索引

### 核心文件
- `SKILL.md` - 主技能定义，包含所有流程和触发词
- `references/skill-meta.md` - Skill 元数据和规范，含首次使用逻辑
- `references/MEMORY.md` - 本文件（用户偏好和文件索引）

### 场景模拟库
- `references/scenarios/README.md` - 场景库使用指南和索引
- `references/scenarios/generic.md` - 场景模板（基类）
- `references/scenarios/boss/` - Boss类别场景（5个）
- `references/scenarios/colleague/` - Colleague类别场景（4个）
- `references/scenarios/friend/` - Friend类别场景（5个）
- `references/scenarios/crush/` - Crush类别场景（5个）

### 动态生成器
- `references/scenario-generator.md` - 场景动态生成规范（fallback机制）

### 人格数据
- `references/simulation-profiles.md` - 16种人格类型档案（说话风格、情绪外显度）
- `references/personality-types/[类型].md` - 16种人格详细档案（核心特质、优势、弱点）

