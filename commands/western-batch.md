# Western Art Critique Batch Processing

执行Western艺术评论批量生成任务。

## 参数
- `$ARGUMENTS`: 可选，指定操作类型 (status/run/merge/sync)

## 工作流程

### Step 1: 检查当前状态
运行以下命令查看进度:
```bash
cd "/mnt/i/VULCA 2.0/VULCA2.0_Project/experiments"
source ../.venv/bin/activate
python scripts/western_batch_workflow.py status
```

### Step 2: 根据参数执行操作

如果 `$ARGUMENTS` 包含 "status" 或为空:
- 只显示状态，不执行其他操作

如果 `$ARGUMENTS` 包含 "run" 或 "batch":
1. 确定下一个待处理的批次ID
2. 准备批次输入文件
3. 使用Task工具调用western-image-critique-agent生成评论
4. 验证输出质量
5. 更新进度

如果 `$ARGUMENTS` 包含 "merge":
- 将所有未合并的批次同步到LanceDB

如果 `$ARGUMENTS` 包含 "sync":
- 同步所有待处理数据到LanceDB

### Step 3: 批量生成流程

对于每个批次:
1. 运行 `python scripts/western_batch_workflow.py prepare {batch_id}` 准备输入
2. 使用Task工具启动western-image-critique-agent:
   ```
   Task(
     subagent_type="western-image-critique-agent",
     prompt="处理 checkpoints/western_batch_{batch_id:03d}_input.json 中的图像，生成双语评论，保存到 checkpoints/western_batch_{batch_id:03d}_output.json",
     run_in_background=true
   )
   ```
3. 等待Agent完成后验证: `python scripts/western_batch_workflow.py validate {batch_id}`
4. 每完成4个批次（100条）执行一次合并: `python scripts/western_batch_workflow.py merge {start} {end}`

### 质量要求
- 中文评论: ≥200字
- 英文评论: ≥150词
- 维度覆盖: ≥18个WE_L1-L5维度
- 质量分数: ≥85

### 检查点位置
- 输入: `checkpoints/western_batch_{NNN}_input.json`
- 输出: `checkpoints/western_batch_{NNN}_output.json`
- 进度: `checkpoints/western_expansion_progress.json`

### 数据库
- LanceDB: `/home/yhryzy/vulca_lancedb`
- 表: `matched_pairs`
