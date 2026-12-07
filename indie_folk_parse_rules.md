# 雀乐（indie.cn）Folk 分类解析规则

适用脚本：`scrape_indie_folk.py`（同目录）。目标是抓取官方分类的**元数据**，不下载音频。
最后实测：2026-12-07，Folk 共 287 期 / 3,221 首曲目。

## 1. 站点入口与 URL 规则

| 用途 | URL 形式 | 说明 |
|---|---|---|
| 分类首页 | `https://www.indie.cn/music/Folk` | 列出 VOL 卡片与分页链接 |
| 分类分页 | `https://www.indie.cn/music/Folk/<page>` | 页码从首页链接中提取最大值 |
| VOL 详情 | `https://www.indie.cn/vol/<id>` | 内嵌该期全部歌曲 JSON |
| 音频直链 | `https://cdn2.indie.cn/indie/song/<id>/<n>.mp3` 或 `https://cdn2.indie.cn/indie/music/<5位目录>/<n>.mp3` | 由 JSON 的 `src` 字段给出，两种路径族并存 |
| 封面 | JSON 的 `pic` 字段 | 多为 `.jpg`，也有 `.jfif` / `.png` / `.webp`；存在 2 条无效值 |
| 歌词 | JSON 的 `lrc` 字段，`.lyric` 后缀 | 3,221 首中 2,743 首有值，其余为空字符串 |

官方分类名：`Ambient / Blues / Britpop / Classical / Country / DarkWave / Electronic / Experimental / Folk / HipHop / Jazz / Mandarin / Metal / Pop / Post-Rock / Punk / Reggae / Rock / Soundtrack / WorldMusic`，另有 `all`。

## 2. 期号发现

1. 请求分类首页，用 `href="/music/Folk/(\d+)"` 提取所有页码，取最大值 `max_page`（无匹配时按 1 页处理）。
2. 并发请求第 1..max_page 页，用 `href="/vol/(\d+)"` 汇总期号，去重后倒序排列。
3. 注意分页链接出现在 HTML 的 `href` 属性中，不是接口返回；站点没有公开的 JSON API。

## 3. VOL 页面数据提取

页面是 Next.js 服务端渲染，歌曲数据嵌在 `self.__next_f.push(...)` 的 RSC 流里，不能直接按普通 JSON 解析。同一份歌曲数据会在流里出现两次（一次带 `\n` 转义，一次原生 JSON），靠 `id` 去重即可。

### 3.1 预处理（顺序不能颠倒）

```python
text = text.replace('"])</script><script>self.__next_f.push([1,"', "")
text = text.replace("'])</script><script>self.__next_f.push([1,'", "")
text = (text.replace('\\"', '"')
            .replace("\\u0022", '"')
            .replace("\\u003c", "<")
            .replace("\\u003e", ">"))
text = re.sub(r"\\u([0-9a-fA-F]{4})", decode_unicode_escape, text)
```

```python
def decode_unicode_escape(match: re.Match) -> str:
    code = int(match.group(1), 16)
    return match.group(0) if 0xD800 <= code <= 0xDFFF else chr(code)
```

- 第一步移除 Next.js 的**脚本块拼接标记**。长 JSON 会被拆到多个 script 块，标记本身带引号，不先移除会让字段值在标记处被截断——曾导致 `duration` 解析成 `4` 这类残缺值。
- 第二步做转义还原：`\"` → `"`，`\u0022` → `"`，`\u003c` / `\u003e` → `<` / `>`。
- 第三步是**通用 `\uXXXX` 还原**，否则歌名会留下字面量，例如 `Blue \u0026 You` 而不是 `Blue & You`。Folk 数据里修正了 154 处。代理项（`\uD800`–`\uDFFF`）单独还原会产生无效字符，保持原样。

### 3.2 歌曲正则

```python
SONG_RE = re.compile(
    r'"id":"(?P<id>[^"]+)","title":"(?P<title>[^"]*)",'
    r'"artist":"(?P<artist>[^"]*)","album":"(?P<album>[^"]*)",'
    r'"src":"(?P<src>[^"]+)","pic":"(?P<pic>[^"]*)",'
    r'"lrc":(?P<lrc>null|"[^"]*"),"journalNo":"(?P<vol>\d+)","songNo":(?P<no>\d+)'
    r'[^}]*?"duration":"(?P<dur>[^"]*)"'
)
```

关键点：

- `lrc` 字段既有字符串也有 `null`，必须写成 `(?P<lrc>null|"[^"]*")`，否则整期会解析为空（曾造成 39 期空期）。
- 正则捕获的 `lrc` 字符串**自带首尾一对引号**，例如 `"https://cdn2.indie.cn/.../00.lyric"`。直接写入 CSV 会得到不可用的 URL（请求时报 `unknown url type: %22https`）。必须去掉首尾引号，`null` 归一为空字符串。
- `duration` 不一定紧跟 `songNo`，中间还有其他字段，用 `[^}]*?` 跨过去，不能写死相邻。
- 字段顺序以页面实际结构为准；若站点改版，只需改这一处正则。抽样 30 期用 `"journalNo":"<v>","songNo":<n>` 集合对照，正则无漏抓。

### 3.3 过滤与排序

- `journalNo` 必须等于当前请求的期号：VOL 页面会混入相邻期的推荐歌曲，不过滤会重复计数。
- 按 `id` 去重（同一首歌在同一页可能出现两次）。
- 按 `songNo` 升序排列，保留官方曲目顺序。
- 页面里还有一个 `journalInfo` 对象也带 `journalNo`（例如 `"journalInfo":{"id":"...","journalNo":"669","title":"Perfect Day"}`），它不是歌曲，**不能**用 `"journalNo"` 的出现次数来核对曲目数；要用 `"journalNo":"<v>","songNo":<n>` 或 `SONG_RE` 的匹配结果。

### 3.4 期标题

`<title>(.*?)</title>` 提取后去掉后缀 `" - 雀乐"` 并 strip。Folk 287 期标题无空值、无残留后缀。

## 4. 字段映射

| JSON 字段 | CSV 列 | 处理 |
|---|---|---|
| `journalNo` | 期号 | 格式化为 `Vol.<id>` |
| 页面 `<title>` | 期标题 | 去 ` - 雀乐` |
| `songNo` | 曲目号 | 转整数，升序排序键 |
| `title` | 歌名 | 原样，不做 strip |
| `artist` | 音乐人 | 原样，不做 strip；多位音乐人以 `;` 分隔 |
| `album` | 专辑 | 原样，不做 strip |
| `duration` | 时长 | `m:ss` 字符串，校验 `^\d+:\d+$` |
| `src` | 音频URL | 直链，可 HEAD 取字节数 |
| `pic` | 封面URL | 原样，含无效值时不修补 |
| `lrc` | 歌词URL | 去首尾引号；`null` → 空字符串 |

## 5. 数据边界情况

| 现象 | 实测规模 | 处理 |
|---|---|---|
| 音频路径 `/indie/song/<id>/<n>.mp3` | 2,902 首 | 直链 |
| 音频路径 `/indie/music/<目录>/<n>.mp3` | 319 首 | 直链，目录为 5 位数字 |
| 音频文件名不是 `00.mp3` | 1,114 首、810 种文件名（`01.mp3` 等） | 不能用固定文件名拼 URL，必须取 `src` |
| 封面无效值 | 2 条：`.../indie/null`、`.../indie/` | 原样保留，下载前需过滤 |
| 跨期重复音频 | 7 首（同一 `src` 出现在两期） | 这些条目的 `id` 不同，按 `id` 去重无法消除；要去重需按 `src` |
| 文本首尾空格 | 歌名 505、音乐人 410、专辑 89 | 源数据原样，不 strip；搜索时注意 |
| 歌名/专辑含 `\u0026` | 修正前 154 处 | 由通用 `\uXXXX` 还原解决 |
| 曲目数分布 | 每期 1–17 首，131 期为 10 首 | 不做异常剔除 |
| 时长范围 | `00:xx` – `13:58`，无 `0:00` | 统一 `m:ss`，无小时字段 |

## 6. 输出文件

| 文件 | 内容 |
|---|---|
| `indie_Folk_catalog.csv` | 11 列：分类 / 期号 / 期标题 / 曲目号 / 歌名 / 音乐人 / 专辑 / 时长 / 音频URL / 封面URL / 歌词URL；UTF-8 BOM |
| `indie_Folk_vols.csv` | 4 列：分类 / 期号 / 期标题 / 曲目数；UTF-8 BOM |
| `indie_Folk_catalog.html` | 同一份数据的可搜索视图，支持按期号、歌名、音乐人、专辑筛选 |

脚本缓存位于 `/tmp/indie_Folk_cache.json`，键为期号字符串；重跑时命中缓存的期不再请求，便于增量补齐。删除该文件即可强制全量重抓。**注意**：缓存里保存的是已解析数据，若日后修改解析规则，需对缓存做同样修正后重生成输出，否则旧数据会一直沿用。

## 7. 校验口径

每次抓取后检查，任一不为 0 则脚本返回非零退出码：

- 空期数（某 VOL 解析出 0 首）= 0
- 异常时长（不匹配 `^\d+:\d+$`）= 0
- 请求失败期数 = 0

另需人工核对的字段级口径：

- 歌词 URL 不带首尾引号，且可直接请求（抽样实测去引号后返回 200）
- 歌名/音乐人/专辑/URL 中无 `\uXXXX` 字面残留

2026-12-07 实测结果：287 期、3,221 首、跨期重复音频 7 首、按 `src` 去重 3,214 首、2,714 位音乐人、3,018 张专辑、总时长 212 小时 9 分；抽样 40 首 HEAD 实测平均单曲 4.16 MB，推算 Folk 全量约 13.7 GB。

## 8. 复用

`scrape_indie_folk.py --category Rock` 可把同一套规则套到其他官方分类，输出文件名自动变为 `indie_Rock_*`。若站点改版，优先按第 3 节调整 `unescape_next()`、`clean_lrc()` 与 `SONG_RE`，其余逻辑不用动。
