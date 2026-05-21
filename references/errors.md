# 错误码

基于 saveOrder 响应结构。

| 错误码 | 说明 | 处理建议 |
|--------|------|---------|
| 200 | 成功 | — |
| 参数缺失 | title/orderFeedbackContent/type/systemId 任一为空 | 回跳到引导补充环节，补全后再提交 |
| API 不可达 | saveOrder 无响应 | 提示用户"需求管理工具暂时不可用"，暂存内容，建议等恢复后重试 |
| queryWoSystem 不可达 | 无法获取系统列表 | 回退：直接询问用户系统名称，systemId 传 0 并附带备注 |
