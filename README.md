# 资源盒子数据仓库

资源盒子小程序 / HTML 原型使用的资源数据。

## 目录结构

- `data/resources.json` —— 资源数据（48 条真实资源）
- `covers/1.svg` ~ `covers/48.svg` —— 资源封面图

## 数据结构

`resources.json` 是资源对象数组，每个资源字段如下：

| 字段 | 说明 |
|------|------|
| id | 唯一编号 |
| title | 资源标题 |
| category | 分类：tool / design / learn / dev / doc |
| cover | 封面图 URL（指向本仓库 covers/ 目录） |
| desc | 一句话简介 |
| detail | 详细信息（可含换行） |
| tags | 标签数组 |
| author | 作者 |
| downloadUrl | 官网 / 下载地址 |
| likes / collects / views | 点赞 / 收藏 / 浏览数 |
| size | 资源类型 |
| version | 支持平台 |
| updateTime | 收录日期 |
| badge | 角标（热门 / 精选 / 空） |

数据最后更新：2026-12-07
