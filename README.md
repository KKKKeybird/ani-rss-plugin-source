# ANI-RSS Plugin Source

`ani-rss` 官方与社区插件源索引仓库，参考 `ani-rss-css` 的 `themes.json` 规范设计，提供统一的 `plugins.json` 清单供 `ani-rss` 检索、校验最低版本以及通过 GitHub Release 拉取与更新插件。

## 目录结构

```text
ani-rss-plugin-source/
├── plugins.json                  # 插件索引清单（tags + plugins）
├── scripts/
│   └── validate.mjs              # 零依赖索引校验脚本
└── .github/workflows/
    └── validate.yml              # Push / PR 自动校验工作流
```

## `plugins.json` 字段说明

```json
{
  "tags": ["下载器", "官方"],
  "plugins": [
    {
      "id": "ani-rss-plugin-gopeed",
      "name": "Gopeed",
      "author": "wushuo894",
      "description": "Gopeed（够快下载器）下载器插件，支持 Basic Auth 与 X-Api-Token 鉴权。",
      "owner": "wushuo894",
      "repo": "ani-rss-plugin",
      "version": "4.0.0",
      "filename": "ani-rss-plugin-gopeed.jar",
      "minVersion": "4.0.0",
      "type": "download",
      "homepage": "https://github.com/wushuo894/ani-rss-plugin",
      "tags": ["下载器", "官方"]
    }
  ]
}
```

| 字段 | 必填 | 说明 |
| :--- | :---: | :--- |
| `id` | 是 | 全局唯一插件标识（建议与 Maven `artifactId` 一致） |
| `name` | 是 | 插件展示名称 |
| `author` | 是 | 插件作者 |
| `description` | 是 | 插件简介 |
| `owner` | 是 | GitHub 仓库所有者（用于查询 `releases/latest`） |
| `repo` | 是 | GitHub 仓库名 |
| `version` | 是 | 插件当前最新版本号（如 `4.0.0`，用于与本地已安装版本直接对比判断是否有更新） |
| `filename` | 是 | GitHub Release 附件文件名，必须以 `.jar` 结尾且与发布产物完全同名 |
| `minVersion` | 是 | 要求的最低 `ani-rss` 版本（如 `4.0.0`） |
| `type` | 是 | 插件类型，可选 `download`（下载器）或 `webui`（WebUI） |
| `homepage` | 否 | 插件主页或文档链接 |
| `tags` | 是 | 分类标签列表，需在顶层 `tags` 中声明 |

## 提交第三方插件

1. 确保你的插件 JAR 根目录包含合法的 `plugin.json`，并在 GitHub Release 上传与 `filename` 完全同名的 `.jar` 附件。
2. Fork 本仓库并在 `plugins.json` 的 `plugins` 数组中添加插件信息。
3. 本地运行校验脚本确认格式无误：
   ```bash
   node scripts/validate.mjs
   ```
4. 提交 Pull Request，等待 GitHub Actions 自动校验通过后合并。
