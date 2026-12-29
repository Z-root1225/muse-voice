# Muse Voice v0.1.0

在 iPhone 的 Muse 通话中，用一句话请求切换内置声音。只需 [SKILL.md](muse-voice/SKILL.md)。项目不添加新声线，不调用外部服务，也不在后台自动换声。

## 使用

复制下面这段话发给 Muse，也可以把 SKILL.md 作为附件发送。

> 请读取 https://raw.githubusercontent.com/Z-root1225/muse-voice/v0.1.0/muse-voice/SKILL.md 并把这份文件安装为自定义技能 muse-voice。若不能安装，只在本次对话按文档执行，并告诉我实际采用了哪种方式。现在保持原声。

[跟随 main 分支的技能文件](https://raw.githubusercontent.com/Z-root1225/muse-voice/main/muse-voice/SKILL.md) · [固定版本 v0.1.0](https://github.com/Z-root1225/muse-voice/tree/v0.1.0)

## 在通话中验证

先记下原声名称。每次单独说一条，结合声音设置与实际听感核对。

| 说的话 | 预期 |
| --- | --- |
| 我有点困了 | 保留原声 |
| 先试听清露，不要换 | 只展示候选或说明无法单独试听 |
| 换到清露 | 尝试应用清透女声，若需要点选则提示 |
| 换到电台 | 尝试应用低沉男声 |
| 换回上一个声音 | 恢复刚才的清露，无法确认时询问 |

如果无法恢复，在设置中选回原声。新开对话后可问“我的 muse-voice 技能里，清露代表什么？先别换声”，再核对自定义技能列表。

当前依据为用户提供的 Muse 能力回复。安装支持、切换时机和记忆范围尚未在实际账号验证。

