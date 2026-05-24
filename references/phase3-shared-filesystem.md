# Phase 3 共享文件系统方案（已验证）

## 背景
3个子Agent各自提出完整方案（产品/技术/设计），每份方案500-800行。
如果通过context全量投喂，3份方案≈2000行 → 极易超限。

## 解决方案：共享文件系统

```
主Agent侧：
  1. 写 context.md 到 /tmp/memory/phase3/（包含项目背景+需求+竞品发现）
  2. 启动3个分身，每个只给 context.md 路径
  3. 分身用 read_file 读取 context → 提出方案 → write_file 写回 plan_*.md
  4. 启动3个交叉评分分身，每个read_file读取其他两个方案 → 评分 → 写回 cross_*.md

子Agent侧（任务配置）：
  context: "项目背景在 /tmp/memory/phase3/context.md，用read_file读取"
  toolsets: ["file", "terminal"]
```

## 为什么有效
- context只传"索引路径"，不传"全部内容"
- 每个分身按需读取，可多次读取（分批读长文件）
- 结果持久化，其他分身可随时查阅
- 避免了context全量投喂的超限风险

## 注意事项
1. 子Agent的working directory和主Agent不同
   - 用绝对路径 `/tmp/memory/phase3/` 而不是相对路径
2. 子Agent用 read_file 工具，不是 cat 命令
3. 交叉评分时，每个分身要同时读3个文件（自己的+另外两个）
   - 这需要多次 read_file 调用
4. 总耗时估算：3个提案≈2-3min + 3个评分≈2min = 4-5min（并行）
