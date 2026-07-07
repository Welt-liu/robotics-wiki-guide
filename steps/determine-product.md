# 确定产品

在 `wiki-documents` 仓库中执行 `git log -1 --name-only` 获取最近一次提交涉及的文件路径，提取文件所在的产品文件夹名称，匹配 `robotics-wiki-skill` 中对应的产品文件夹。

## 匹配规则

| 提交文件所在文件夹 | robotics-wiki-skill 产品文件夹 |
|---|---|
| `B601_DM` | `reBot_Arm_B601_DM` |
| `B601_RS` | `reBot_Arm_B601_RS` |
| `ReachyMini` | `Reachy_Mini` |
| `SO_ARM` | `SO100_SO101` |
