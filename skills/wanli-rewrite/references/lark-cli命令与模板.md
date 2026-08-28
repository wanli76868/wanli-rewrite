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
| 逻辑审查 | 文本 | d-check 步产出：✅/⚠️ 逻辑连贯无断裂 + 问题点/标记残留说明 |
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

## 拆分审查（a-split 步检查项）

对清洗后的内容两查，结论记入汇报或「逻辑审查」字段：

1. **字数检查**：清洗后观点 >500 字（3.5 字/秒 ≈ 143 秒，单条超 2 分半过长）→ 判「过长需拆分」。
2. **重点数检查**：内容含 ≥2 个相互独立、可各自成条的重点（话题跳跃/多个并列论点/「第一第二第三」式结构）→ 判「多重点需拆分」。

**命中任一 → 拆分**：按重点边界拆成 2-3 条，每条分别 `+record-batch-create` 建独立记录（原始文本=对应片段一字不改，碎片灵感/观点=对应片段清洗版，流程状态=①待采集），然后逐条走 4-10 步；原记录若已建则置 `⑦跑题待复核` 或删除，避免重复处理。
**均不命中 → 单条继续**。

> 经验阈值：单条逐字稿理想区间 250-450 字（约 70-130 秒）。用户一次口述超过 600 字几乎必含多个重点。

## 逻辑审查（d-check 步检查项）

对「视频逐字稿」三查，结论写入「逻辑审查」字段（`✅/⚠️ + 具体说明`）：

1. **逻辑断裂**：论点-论据-结论是否闭环；案例/数据是否支撑观点；有没有"说了 A 跳到 C"的断层。
2. **前后不相关**：段落之间衔接是否自然；开头（第一句=事情本身）与结尾（结语收束）是否呼应。
3. **结构标记残留**：稿内是否残留 `（第一句=事情本身）` `（正文）` `（结语）` `（开头）` 等括号标注——口播前需去除（清洗时一并处理，或审查结论中提示）。

## 踩坑（中文引号 / 复杂 JSON / 文件路径）

1. **含中文引号或转义复杂的 JSON 走文件传**。`--json '{"...":"含「中文引号」的内容"}'` 内联时如果 shell/CLI 把中文引号字符当成控制字符会报 `invalid character 'ä' after object key:value pair` 之类错误。**改用文件传**：先用 Write 把 JSON 写到本地文件，再 `lark-cli ... --json @_xxx.json --as user`。
2. **文件路径必须相对当前目录**。`--json @/abs/path/file.json` 会报 `--file must be a relative path within the current directory`。解决：先 `cd` 进工作目录，再用 `--json @_xxx.json`。或者把 JSON 文件放到当前工作目录下再引用。
3. **单条记录可以走文件，多条批量也走文件**。一旦涉及长文本或中文标点（尤其是 `「」` `""` `''`），统一用文件传最稳。
4. **Write 工具写出的 JSON 文件可能不落盘**（沙箱同步问题：Write 成功后，下一条 bash 命令里 `--json @file.json` 报 `cannot open JSON file`）。**最稳做法：同一 bash 命令内 `cat > _xxx.json << 'EOF' ... EOF` 写文件 + 紧跟 `lark-cli ... --json @_xxx.json`**，一气呵成，写完即删。不要在两次 bash 调用之间依赖 Write 产物。
5. **沙箱回放/重试可能导致 record 被创建两次**（症状：主表里出现两条「碎片灵感/观点」前 30 字相同的记录，一条是完整的 `⑤已出稿` 出稿版，另一条是 `①待采集` 的未出稿脏数据）。**a 步（创建后）+ f 步（写回后）各做一次查重**：用 `+record-list` 过滤「碎片灵感/观点 contains <前 30 字>」+ 时间窗（如最近 5 分钟/10 分钟内），若 ≥2 条：复用最新且字段完整的那条、删除重复的脏数据。流水线已内置这两个查重步骤（见 SKILL.md）。
