# lark-cli 命令与模板（万里改写skill 参考）

> 需要完整命令示例或 JSON 模板时读取本文件。base_token=`{{BASE_TOKEN}}`，table_id=`{{TABLE_ID}}`。

## 环境准备（每条命令前）

```bash
export NODE_OPTIONS=""
export PATH="$PATH:<lark-cli 所在目录>"
```
本机示例（按实际安装路径替换）：`~/.workbuddy/binaries/node/cli-connector-packages`。

## 读取

### 读取待处理记录（①待采集）

```bash
lark-cli base +record-list --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --filter-json '{"logic":"and","conditions":[["流程状态","intersects",["①待采集"]]]}' --format ndjson --as user
```

### 读取单条记录指定字段

```bash
lark-cli base +record-get --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --record-id <record_id> --field-id "字段名" --as user
```

## 写入

### 批量更新（写回字段 / 改状态）

```bash
lark-cli base +record-batch-update --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --json '{"update_records":{"<record_id>":{"流程状态":"②采集中"}}}' --as user
```

### 批量创建（新碎片进表）

```bash
lark-cli base +record-batch-create --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --json '{"create_records":[{"原始文本":"原文","碎片灵感/观点":"清洗版","流程状态":"①待采集"}]}' --as user
```

⚠️ create 的 JSON 结构是 `{"create_records":[{字段:值}]}`；**不是** `{"records":[{"fields":{...}}]}`。

## 字段操作

### 创建字段

```bash
lark-cli base +field-create --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --json '{"字段名":"文本"}' --as user
```

### 字段列表（顺序）

```bash
lark-cli base +field-list --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --as user
```

### 更新字段定义（改选项等）

```bash
lark-cli base +field-update --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --field-id <field_id> --json '<完整定义>' --yes --as user
```

⚠️ **PUT 全量覆盖语义**：改 select 选项须先 `+field-get` 读原 options，再整组带回，否则丢选项。

### 删除字段

```bash
lark-cli base +field-delete --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --field-id <field_id> --yes --as user
```

## 视图操作

### 视图列表

```bash
lark-cli base +view-list --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --as user
```

### 设置视图可见字段与顺序（数组顺序=列顺序）

```bash
lark-cli base +view-set-visible-fields --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --view-id <view_id> --json '{"visible_fields":["字段名",...]}' --as user
```

### 创建视图

```bash
lark-cli base +view-create --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --json '{"name":"视图名","type":"gallery"}' --as user
```

## 写回字段全集（d 步到 e 步）

| 字段 | 类型 | 说明 |
|------|------|------|
| 流程状态 | 单选 | ①待采集→②采集中→⑤已出稿 / ⑦跑题待复核 |
| 原始文本 | 文本 | 口述原文一字不改（底稿） |
| 碎片灵感/观点 | 文本（主字段） | 语义清洗版 |
| 短视频类型 | 单选 | 知识型/判断型/经历型/展示型 |
| 内容要素 | 多选 | 素材/争点/议程/选题 |
| 选题生成维度 | 多选 | 发现知识/选择案例/组织关系结构/传播设计 |
| 战略目标 | 单选 | 涨粉冷启动/建立信任/人设强化/精准转化/IP定位 |
| 核心争点 | 文本 | 一句话冲突/分歧钩子 |
| 知识点提炼 | 文本 | 核心知识/原理 |
| 案例/故事素材 | 文本 | 实例/故事/数据 |
| 关系结构 | 文本 | 因果/对比/递进/反差 |
| 传播设计 | 文本 | 开头=事情本身+机位+场景+节奏 |
| 参考素材链接 | 文本 | 来源链接 |
| 业务相关性判定 | 单选 | 强相关/弱相关/跑题无关 |
| 相关性说明 | 文本 | 一句话理由 |
| 视频逐字稿 | 文本 | 完整口播稿（don 铁律） |
| dbs诊断结论 | 文本 | 五维诊断+开头检查+铁律结论 |
| 视频标题 | 文本 | 事情本身一句话 |
| 开场第一句 | 文本 | 逐字稿第一句 |
| 结构提纲 | 文本 | ①②③记忆点 |
| 结尾结语 | 文本 | 逐字稿最后一句 |
| 拍摄备忘 | 文本 | 一行拍摄要点 |
| 本条视频目的 | 文本 | 为什么做这条（1句） |
| 预期结果 | 文本 | ①观众记住 ②期望行动 ③回验信号 |
| 核心词 | 文本 | 真领域/需求 1-3 个，/ 分隔 |
| 预估时长(秒) | 数字 | 逐字稿按 3.5 字/秒估算 |
| 录入时间 | 系统创建时间 | 自动标注，勿手动写 |
| 公众号推文 | 文本 | 发布后改写（自动化不碰） |
| 视频链接/地址 | 文本 | 发布后填写（自动化不碰） |
| 使用说明 | 文本 | README 行专用（⑧置顶说明） |

## 残留检查 grep

```bash
lark-cli base +record-get --base-token {{BASE_TOKEN}} --table-id {{TABLE_ID}} --record-id <record_id> --field-id "视频逐字稿" --as user 2>&1 | grep -oE "评论区|点点关注|收藏转发|扎心真相|干货|真相是|请你记住" | sort | uniq -c
```

为空=无残留。
