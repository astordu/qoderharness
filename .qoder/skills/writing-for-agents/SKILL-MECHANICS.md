# Skill 机制（Skill mechanics）

这是 [`writing-for-agents`](SKILL.md) 中专门讲 Skill 的部分，涵盖 frontmatter、调用方式的选择和 router skills。其余写作原则见 `SKILL.md` 中的通用指南。

## 调用方式（Invocation）

两种调用方式需要在两类负担之间权衡。

- **model-invoked（模型可调用）** 的 Skill 保留 `description`，方便 Agent 自主调用，也允许其他 Skill 调用。用户仍可直接输入名称。提供描述增加了 Agent 发现 Skill 的途径，同时保留了用户的调用方式。描述是 Skill 顶层的 context pointer，始终加载，以持续的 context load 换取可发现性。纯参考型 Skill 也适合存放共享资料。多个 Skill 都需要的内容可以集中维护，由各个 Skill 调用。配置时省略 `disable-model-invocation`，面向模型编写描述，列出各个触发分支。这里同样适用 `SKILL.md` 中关于 pointer 的全部写作规则。
- **user-invoked（仅用户可调用）** 的 Skill 对 Agent 隐藏描述。只有用户输入名称才能调用，其他 Skill 也无法调用。这种方式的 context load 为零，代价是增加 cognitive load。用户自己充当索引，需要记得有哪些 Skill。配置时设置 `disable-model-invocation: true`，将 `description` 写成面向用户的一行摘要，去掉触发条件列表。

只有当 Agent 需要自主调用，或其他 Skill 需要调用时，才选择 model-invoked。始终由用户手动触发的 Skill 设为 user-invoked，就能省去相应的 context load。

如果两个 user-invoked Skill 需要同一份参考资料，把资料放在 Skill 系统之外的普通文件中，供任意 Skill 引用。由于两者的描述都对 Agent 隐藏，彼此无法调用，把共享资料放在其中任意一个里都不合适。

## 按调用方式拆分（Splitting by invocation）

按执行顺序拆分的原则见 `SKILL.md`。按调用方式拆分时，有两种情形值得单独提取一个 model-invoked Skill。一是有一个明确的 leading word，平时确实会在 prompt 中使用，而且它本身就应触发该 Skill。二是其他 Skill 需要调用它。新增的描述始终加载，会增加 context load，因此独立调用带来的收益要值得这份开销。

## 路由型 Skill（Router skills）

当 user-invoked Skill 多到记不住时，可以用一个 **router skill** 降低累积的 cognitive load。它本身也由用户手动调用，列出其他 Skill 的名称和各自的适用时机。这样用户只需记住一个入口。它只能提示用户选哪个，无法代为调用。其他 user-invoked Skill 的描述对 Agent 不可见，只有用户能触发它们。
