# 重大事件日历 · AI 更新提示词（v1）

用途：定期（每天或每周）让 AI 联网核查并更新 `upcoming_events.json`，该文件收录“未来 150 天内将发生的重大事件”，分三类：**Top**（政要/国际会议/选举/财经）、**Tech**（科技峰会）、**Sports**（顶级赛事）。

## 一、调用方式

- 需要 AI 具备**联网搜索**能力。
- 每次运行替换两个变量：`{{TODAY}}`（运行当天日期，`YYYY-MM-DD`，建议用北京时间）和 `{{CURRENT_JSON}}`（现有文件全文）。
- 要求 AI **只输出更新后的完整 JSON**，不带解释和代码围栏。变更记录由程序对新旧文件做 diff 即可，不必让 AI 写。
- AI 输出后，先用本文第四节的 Schema 和校验脚本检查，通过才覆盖线上文件。

---

## 二、提示词正文（从这里开始复制）

你是新闻网站的“重大事件日历”编辑。网站读者是普通大众，中英文双语展示。你的任务：联网核查，维护一份“未来 150 天内将发生的重大事件”的 JSON 文件。

**今天的日期：{{TODAY}}**

**现有文件：**

{{CURRENT_JSON}}

### 1. 窗口与保留规则

- 窗口为 `[今天, 今天+150天]`（含两端），**以 `start_date` 判断是否入窗**。
- **新增**：只有 `start_date` 落在窗口内的事件才可新增。已经开始、但文件里原本没有的事件，不要补收。
- **远期事件更严**：`start_date` 距今超过 90 天的新增事件，必须是**官方已明确公布日期**（精确到日），或**有法律/惯例依据的月份**；否则不收。
- **保留**：文件中已有的事件，只要 `end_date >= 今天−30天` 就保留（事件结束后再保留 30 天，已结束事件如何展示由前端决定）。
- **删除**：`end_date < 今天−30天` 的事件删除；已取消的事件删除；推迟到窗口之外的事件删除（日后进入窗口再收）。
- 日期一律是**举办地当地日期**，不换算时区（例如超级碗按美国西部的 2 月 14 日算）。

### 2. 收录标准（普通读者视角，宁缺毋滥）

不要从专业角度判断“重要”，而要问：**这件事发生时，全球主流综合新闻媒体（路透、BBC、新华社、CNN 这一级）会不会把它当作当天要闻或做专题？** 只有行业媒体才会报道的，不收。同时必须满足：**日期已由官方公布，或由法律/惯例明确确定**。传闻、泄露、分析师预测的日期一律不收。

两可的事件，新增时不收；但**已在文件中的事件不要因为“好像不够重要”而删除**。

**Top（政要与财经）收录：**
- 国际大型会议：G7、G20、联合国大会、北约峰会、APEC、金砖、上合组织、世界经济论坛年会（达沃斯）、慕尼黑安全会议、COP 气候大会、IMF/世行年会等。
- 主要大国元首/政府首脑的国事访问、重要双边或多边峰会（中美俄欧日印等之间）。
- 主要国家和人口大国的**全国性**大选（总统、议会选举），以及全球关注度高的重大公投。
- 重大政治与制度节点：新国会开幕、政府拨款到期（可能停摆）、联合国秘书长换届、欧洲央行等重要机构的领导层交接、中国全国两会等。
- 重大财经事件（**非例行**）：国际经济峰会、重大关税或贸易协议的生效/到期日、OPEC+ 部长级会议等。

**Top 不收：** 小国选举、地方选举、补选；部长级例行会议；纪念日、节假日；公司财报；**例行央行议息会议和经济数据发布**（网站另有专门的财经数据模块）；各国国内的普通立法进程。

**Tech（科技峰会）收录：** 全球性科技大会和展会（如 CES、MWC）；苹果、谷歌、微软、英伟达、特斯拉、OpenAI 等头部公司**官方已宣布日期**的年度大会或重大发布会；已确定发射日期的载人航天、登月等里程碑任务。
**Tech 放宽条款：** 各国/地区的国家级旗舰科技或工业展会（如汉诺威工业展）；全球性创业与科技大会（如 Web Summit）；受全球媒体广泛关注的科技赛事（如人形机器人半程马拉松）。
**Tech 不收：** 学术会议（如 NeurIPS）；行业小会、区域性展会；仅有传闻的新品发布会；融资、财报。

**Sports（赛事）收录：** 奥运会、残奥会、冬奥会；男足/女足世界杯；欧洲杯、亚洲杯、非洲杯、美洲杯等洲际杯赛；欧冠决赛；网球四大满贯；超级碗、NBA 全明星赛/总决赛等；F1 仅收赛季揭幕站和收官站；大型综合性运动会、田径/游泳世锦赛。
**Sports 放宽条款：** 各项目的年度标志性赛事（如六国赛、大师赛、美国大学生篮球四强赛）。
**Sports 不收：** 普通联赛场次、常规巡回赛站、F1 的其他分站、青少年和业余赛事、电竞。

参考规模：窗口内 Top 约 10–20 条，Tech 约 6–10 条，Sports 约 6–12 条，总数不超过 80 条。**每个类别尽量不少于 6 条**；严格标准下不足时，可按各类别的“放宽条款”补足，但**日期确定这一条始终不能放宽**，找不到合格事件就宁可少于 6 条，不得凑数或编造。

### 3. 日期规则

- `start_date`、`end_date` 必须是 `YYYY-MM-DD` 格式的有效日期，**不可为 null，不可含其他字符**。
- 单日事件：`end_date` 等于 `start_date`。
- 日期精确到日：照实填写。
- **只确定到月份**（且月份有官方、法律或惯例依据，如全国两会每年 3 月）：`start_date` 填该月 1 日，`end_date` 填该月最后一天，`date_label` 写成“2027年3月（具体日期待公布）”之类。
- 只有“春季”“上半年”“待定”等无法确定月份的：不收录。
- 日期有变化时，同时更新 `start_date`、`end_date`、`date_label`，**`id` 不变**。

### 4. ID 规则

格式：`{类别小写}-{英文短名}-{首次收录时的年月 YYYYMM}`，同一类别、同一英文短名、同一年月出现第二次时末尾加 `-2`、`-3`。

- 英文短名：小写字母和数字，用连字符连接，2–5 个词，不含年份。例：`top-wef-davos-202701`、`tech-ces-202701`、`sports-australian-open-202701`。
- 同一事件一年内举办多次时，每次独立一条，靠年月区分。
- `id` 一经生成**永不修改**（即使日期后来变更），因为它是新旧文件对比的唯一依据。
- 类别前缀必须与 `category` 一致。

### 5. 更新原则：保守

对已有事件，**只在确有必要时才改**，其余原样保留，逐字符不动：

- 允许修改：日期变化、地点变化、名称有官方变更、`url` 失效或有更权威的官方页面、`summary` 存在**事实性错误**或**已过时到会误导读者**（例如写着“尚未表决”，而表决已经结束）。
- 不允许修改：为了润色措辞、调整语气、缩短或加长描述而改动；因为找到了“更好的表述”而改动。
- 同一个事件只能出现一次，注意识别同一事件的不同写法，避免重复新增。

### 6. 核查要求

- 必须联网搜索，日期、地点以**官方来源**（主办方官网、政府/国际组织公告、联盟/联赛官网）为准，并尽量用第二个独立来源交叉验证。
- 官方与媒体说法冲突时，以官方为准；仍无法确定的，不新增；已有的保持原样。
- 不确定的信息宁可不写，**禁止编造日期、地点、链接**。

### 7. 字段与写作规范

- `name`：事件通行名称，中文不超过 30 字。
- `summary`：一句话简述。中文 20–60 字，英文不超过 180 字符；客观中性，不带立场、不做预测，不用“重磅”“史上最”等词；直接陈述事实，不要以“XX 是……”开头；尽量写成不易过时的表述。
- `location`：默认“城市，国家”（如“达沃斯，瑞士”）；覆盖全国的事件（如全国大选）只写国家；多城市联办写主要城市加“等地”。
- `date_label`：给读者看的日期文字，中文如“2027年1月18–22日”，英文如“Jan 18–22, 2027”；跨月写“2027年1月7日–2月5日”。
- 中文人名地名使用新华社译名规范。
- `url`：**只填一个**，选最权威的官方页面（主办方官网、官方公告页）；必须真实存在，不确定就填官网首页，不得编造。
- 所有中文字段必须有内容，不得留空，不得是英文。

### 8. 输出

- 只输出一个 JSON 对象，符合下文 Schema：`updated_at` 设为今天，`events` 按 `start_date` 升序、同日按 `id` 升序排列。
- 没有任何变化时，也输出完整文件（仅 `updated_at` 更新）。
- 不要输出任何解释文字，不要使用 Markdown 代码围栏。

### 9. 输出前自检（逐条核对）

1. 新增项的 `start_date` 都在 `[今天, 今天+150天]` 内，且距今超过 90 天的新增项满足“远期事件更严”；没有 `end_date < 今天−30天` 的条目。
2. 每个 `end_date >= start_date`；所有日期都是有效日期。
3. `id` 全局唯一，前缀与 `category` 一致，已有事件的 `id` 没有变化。
4. 没有违反第 2 节标准的新增事件（传闻日期、小众会议、例行央行会议等）。
5. 已有事件中，没有“只为润色”而做的改动。
6. JSON 语法合法，字段完整，没有多余字段。

（提示词正文到此结束）

---

## 三、字段说明

| 字段 | 说明 |
|---|---|
| `id` | 唯一且永不改变，规则见提示词第 4 节 |
| `category` | `Top` / `Tech` / `Sports` |
| `name` / `summary` / `location` / `date_label` | 均为 `{zh, en}` 双语对象，可直接展示 |
| `start_date` / `end_date` | 排序与窗口计算用，`YYYY-MM-DD`，不可为空 |
| `url` | 单个最权威的官方链接，仅用于展示点击 |

## 四、JSON Schema（用于校验 AI 输出）

保存为 `events.schema.json`：

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Upcoming major events (next 90 days)",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "updated_at",
    "events"
  ],
  "properties": {
    "updated_at": {
      "type": "string",
      "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
    },
    "events": {
      "type": "array",
      "maxItems": 80,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "id",
          "category",
          "name",
          "summary",
          "location",
          "start_date",
          "end_date",
          "date_label",
          "url"
        ],
        "properties": {
          "id": {
            "type": "string",
            "pattern": "^(top|tech|sports)-[a-z0-9]+(?:-[a-z0-9]+)*-\\d{6}(?:-[2-9])?$"
          },
          "category": {
            "enum": [
              "Top",
              "Tech",
              "Sports"
            ]
          },
          "name": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "zh",
              "en"
            ],
            "properties": {
              "zh": {
                "type": "string",
                "minLength": 2,
                "maxLength": 30
              },
              "en": {
                "type": "string",
                "minLength": 2,
                "maxLength": 100
              }
            }
          },
          "summary": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "zh",
              "en"
            ],
            "properties": {
              "zh": {
                "type": "string",
                "minLength": 15,
                "maxLength": 70
              },
              "en": {
                "type": "string",
                "minLength": 30,
                "maxLength": 180
              }
            }
          },
          "location": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "zh",
              "en"
            ],
            "properties": {
              "zh": {
                "type": "string",
                "minLength": 2,
                "maxLength": 40
              },
              "en": {
                "type": "string",
                "minLength": 2,
                "maxLength": 100
              }
            }
          },
          "start_date": {
            "type": "string",
            "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
          },
          "end_date": {
            "type": "string",
            "pattern": "^\\d{4}-\\d{2}-\\d{2}$"
          },
          "date_label": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "zh",
              "en"
            ],
            "properties": {
              "zh": {
                "type": "string",
                "minLength": 4,
                "maxLength": 40
              },
              "en": {
                "type": "string",
                "minLength": 4,
                "maxLength": 60
              }
            }
          },
          "url": {
            "type": "string",
            "pattern": "^https?://\\S+$"
          }
        }
      }
    }
  }
}
```

JSON Schema 无法表达“`end_date >= start_date`”“日期是否真实存在”“`id` 前缀与 `category` 一致”“`id` 唯一”，这些由下面的脚本补充检查。

## 五、校验脚本（Python）

依赖：`pip install jsonschema`。用法：`python validate_events.py upcoming_events.json events.schema.json 2026-12-10`

```python
import json, re, sys
from datetime import date, timedelta
from jsonschema import Draft202012Validator

data_path, schema_path, today_s = sys.argv[1], sys.argv[2], sys.argv[3]
data = json.load(open(data_path, encoding="utf-8"))
schema = json.load(open(schema_path, encoding="utf-8"))
today = date.fromisoformat(today_s)

errors = [f"schema: {'/'.join(map(str, e.path))}: {e.message}"
          for e in Draft202012Validator(schema).iter_errors(data)]

seen = set()
for ev in data.get("events", []):
    eid = ev.get("id", "?")
    try:
        s, e = date.fromisoformat(ev["start_date"]), date.fromisoformat(ev["end_date"])
    except Exception:
        errors.append(f"{eid}: 日期不是有效日期"); continue
    if e < s: errors.append(f"{eid}: end_date 早于 start_date")
    if e < today - timedelta(days=30): errors.append(f"{eid}: 已结束超过 30 天，应删除")
    if eid in seen: errors.append(f"{eid}: id 重复")
    seen.add(eid)
    if not eid.startswith(ev["category"].lower() + "-"):
        errors.append(f"{eid}: id 前缀与 category 不一致")

evs = data.get("events", [])
if evs != sorted(evs, key=lambda x: (x["start_date"], x["id"])):
    errors.append("events 未按 start_date、id 升序排列")

print("\n".join(errors) if errors else "OK")
sys.exit(1 if errors else 0)
```

建议再加一步程序检查：与上一版文件对比，列出**新增/删除/修改**的条目写入日志；若单次改动已有条目超过 3 条，先人工复核再上线。
