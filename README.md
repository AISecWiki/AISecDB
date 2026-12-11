# AISecDB

AI 安全知识图谱数据集：用 `sections` 划分板块，用 `entries` 记录实体，用 `tags` 建立实体之间的关联。

## 数据集构成

```
entries.json    数据本体
schema.json     JSON Schema（draft-07），字段定义与约束
LICENSE         数据与 Schema 的许可
```

`entries.json` 包含：

- `$schema`：可选的 Schema 引用，指向 `schema.json`。
- `name`、`description`、`updated`：数据集名称、说明和最后修改日期（YYYY-MM-DD）。
- `sections`：板块数组，顺序即展示顺序。每项包含 `key`、`zh`、`en`，可选 `color`、`desc`、`desc_en`。
- `entries`：实体数组。当前 50 条，按板块分为：
  - `companies` AI 安全公司 16 条
  - `opensource` 开源项目 21 条
  - `articles` 文章与专栏 8 条
  - `resources` 标准与数据集 5 条

实体字段：

- 必填：`name`、`url`、`section`。
- 可选：`desc`、`desc_en`、`tags`、`star`、`region`、`logo`、`post`、`github`、`status`、`added`。
- `section` 必须指向 `sections[].key`；`logo` 只接受 `assets/logos/` 开头的本地路径；`tags` 是跨板块的关联标签。
- 完整字段与约束见 [`schema.json`](./schema.json)。

## 使用方法

直接获取：

```
https://raw.githubusercontent.com/AISecWiki/AISecDB/main/entries.json
```

`raw.githubusercontent.com` 带 `access-control-allow-origin: *`，可以在浏览器里直接 `fetch`。中国大陆网络访问 raw 可能被阻断，正式站点建议在发布时同步一份到自己的域名下，而不是在运行时跨域取。

读取与筛选示例：

```bash
curl -s https://raw.githubusercontent.com/AISecWiki/AISecDB/main/entries.json | jq '.entries | length'

curl -s https://raw.githubusercontent.com/AISecWiki/AISecDB/main/entries.json \
  | jq -r '.entries[] | select(.tags | index("MCP")) | .name'
```

在站点中使用：aisecwiki.github.io 通过 `scripts/pull-data.js` 把 `entries.json` 同步为 `data/entries.js`，再由 `scripts/gen-static.js` 预渲染，当前只保留 `resources` 板块。更新数据后依次运行：

```bash
node scripts/pull-data.js --local ../AISecDB/entries.json
node scripts/gen-static.js
```

引用：

> AISecWiki. AISecDB: AI 安全知识图谱数据集. 2026. https://github.com/AISecWiki/AISecDB

数据采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)（非商业使用、署名、相同方式共享）；`schema.json` 采用 MIT。全文见 [`LICENSE`](./LICENSE)。
