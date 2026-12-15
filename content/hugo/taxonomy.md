---
# 文章的标题
title: "Taxonomy 分类"
# 文章的时间
date: 2026-12-15T10:00:00+08:00
# 文章是否为草稿状态 草稿状态不会发布到文章列表
draft: false
# 文章描述 在文章列表页展示的内容
description: "Hugo 中 taxonomy（分类法）与 term（词项）的概念、配置、front matter 用法和模板调用"
# 文章的过期时间  过期后不会发布到文章列表
#expiryDate:  //.ExpiryDate
# 文章的发布时间  未到达发布时间不会发布到文章列表
#publishDate: //.PublishDate
# 上次修改的日期
#lastmod: // .Lastmod
tags: ["Hugo", "taxonomy"]
categories: ["Hugo"]
# 作者
author: "OverLookArt"
---

> **taxonomy** 是 Hugo 对内容进行分类聚合的机制。文章在 front matter 中声明归属的词项，Hugo 会自动生成对应的列表页。

## 基本概念

| 名称 | 含义 | 示例 |
| --- | --- | --- |
| taxonomy（分类法） | 一个分类维度，对应 front matter 中的一个字段 | `tags`、`categories` |
| term（词项） | 分类法下的具体取值 | `red`、`blue` |
| 单数形式（taxonomy 名） | 配置中使用的名字 | `tag`、`category` |

Hugo 会为每个 taxonomy 生成两类页面：

- 总览页：`/categories/`，列出该分类法下的所有词项。
- 词项页：`/categories/red/`，列出归属该词项的所有文章。

## 默认配置

Hugo 默认启用两个 taxonomy，等价于：

```toml
[taxonomies]
  tag = "tags"
  category = "categories"
```

因此无需任何配置，直接在文章中写 `tags` 与 `categories` 即可生效。

## 在 front matter 中使用

```yaml
---
title: "颜色"
tags: ["red", "blue", "green"]
categories: ["color"]
---
```

- 值必须是数组，即使只有一个词项也要用 `[]` 包裹。
- 同一篇文章可以同时属于多个词项。
- 词项大小写敏感，`color` 与 `Color` 会被视为两个不同的词项。Hugo 生成 URL 时会对词项做 URL 化处理。

## 自定义 taxonomy

在站点配置中声明新的分类法，左边是单数名（用于模板与 URL），右边是 front matter 中的字段名：

```toml
[taxonomies]
  tag = "tags"
  category = "categories"
  series = "series"
  author = "authors"
```

声明后即可在文章中使用：

```yaml
---
title: "Hugo 入门 第 2 篇"
series: ["Hugo入门"]
authors: ["OverLookArt"]
---
```

注意：一旦在 `[taxonomies]` 中声明，就会覆盖默认值。如果仍需要 `tags` 与 `categories`，必须一并写出，否则它们会失效。

## 在模板中调用

读取某篇文章的词项：

```go-html-template
{{ range .GetTerms "tags" }}
  <a href="{{ .RelPermalink }}">{{ .LinkTitle }}</a>
{{ end }}
```

列出某个 taxonomy 的全部词项及其文章数量：

```go-html-template
{{ range $name, $pages := .Site.Taxonomies.tags }}
  {{ $name }}：{{ len $pages }} 篇
{{ end }}
```

`.Site.Taxonomies` 是一个映射，键为 taxonomy 名，值为「词项 → 页面列表」。可以用 `len .Site.Taxonomies` 统计分类法数量。

## 常见问题

- **词项页 404 或为空**：检查 front matter 字段名是否与 `[taxonomies]` 右侧的名字一致，例如 `categories` 而不是 `category`。
- **自定义分类法不生效**：需要在站点配置中声明，仅在 front matter 中写字段不会生成页面。
- **草稿文章是否计入**：`draft: true` 的文章默认不会发布，也不会出现在词项页中。
- **修改后页面未更新**：改动配置后需要重新构建或重启 `hugo server`。

## 参考

- Hugo 官方文档：Taxonomies（分类法）
