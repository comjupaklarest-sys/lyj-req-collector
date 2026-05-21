# API 参考

## saveOrder（创建工单）

写入需求管理工具，lyj-workorder 1.0.4。

| 项 | 值 |
|----|-----|
| 方法 | POST |
| 路径 | `POST /demprob/openclaw/saveOrder` |
| Content-Type | application/json; charset=UTF-8 |

### 请求头

| 头 | 必填 | 说明 |
|----|------|------|
| lyj-openclaw-api-key | 是 | 平台注入的 API Key |
| X-Skill-Service | 是 | `lyj-workorder` |
| Content-Type | 是 | `application/json; charset=UTF-8` |

### 请求体

```json
{
  "title": "需求标题（AI提炼）",
  "orderFeedbackContent": "<p>结构化用户故事，HTML格式</p>",
  "type": "1",
  "secrecyStatus": 0,
  "source": 1,
  "systemId": 123,
  "discoveryStage": 1
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| title | string | 是 | 需求标题，由AI从对话中提炼 |
| orderFeedbackContent | string | 是 | 需求正文，支持HTML，结构化用户故事渲染后填入 |
| type | string | 是 | `1`=需求，`2`=问题 |
| secrecyStatus | integer | 否 | 固定 0 |
| source | integer | 否 | 固定 1 |
| systemId | integer | 是 | 系统ID，来自 queryWoSystem |
| discoveryStage | integer | 否 | 固定 1 |

### 响应

```json
{
  "success": true,
  "errorCode": "0",
  "errorInfo": null,
  "data": 50203
}
```

`data` 为创建成功的需求/工单 ID（整数）。

## queryWoSystem（查询系统列表）

saveOrder 前置接口，获取 systemId 选项列表。

| 项 | 值 |
|----|-----|
| 方法 | POST |
| 路径 | `POST /demprob/openclaw/queryWoSystem` |
| Content-Type | application/json; charset=UTF-8 |
| 鉴权 | `lyj-openclaw-api-key` + `X-Skill-Service: lyj-workorder`（同 saveOrder） |
| 请求体 | 空 body `{}` 即可 |

### 响应

```json
{
  "success": true,
  "errorCode": "0",
  "errorInfo": null,
  "data": [
    {
      "id": 1503,
      "name": "房源盘点",
      "status": 1
    }
  ]
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| data[].id | integer | 系统ID，对应 saveOrder 的 systemId |
| data[].name | string | 系统名称，展示给用户选择 |
| data[].status | integer | 1=启用，仅展示 status=1 的系统 |

## Health 检查

无独立 health 端点。以 queryWoSystem 或 saveOrder 响应可达性为准。

## 版本信息

| 项 | 值 |
|----|-----|
| workorder 版本 | 1.0.4 |
| 文档地址 | `https://i.leyoujia.com/lyj-front/online-markdown/#/mdEditor?docId=22022833` |
