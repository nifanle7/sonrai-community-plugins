# Sonrai 社区插件索引

社区插件源码仍在各自的 GitHub 仓库开发与发布 Release；本仓库是**Sonrai 社区插件索引库**，Sonrai 通过 `SONRAI_PLUGIN_COMMUNITY_INDEX_URL` 探查并展示「社区插件」分区。

## 投稿要求

1. 按 [Sonrai 插件模板](https://github.com/nifanle7/sonrai-releases/tree/main/plugins/template) 建立插件仓库，打 `v<version>` tag 由 CI 确定性打包并发布 `<id>-<version>.zip`。
2. 在本库 `community.json` 增加条目：`id`（不得使用 `official.` 前缀）、`name`、`version`、`author`、`license`、`description`、`media`、`repo`、`url`、`sha256`（64 位小写十六进制）。
3. `url` 必须以 `/<id>-<version>.zip` 结尾且与 Release 一致；提交 PR 时 CI 会下载 zip 校验 sha256 并跑 [validate-plugin.mjs](https://github.com/nifanle7/sonrai-releases/blob/main/plugins/template/scripts/validate.mjs)。
4. 社区插件默认按「社区」分区标记，受能力白名单约束；同 realm 加载仅适用于已审核条目，未审核插件后续走 iframe 沙箱。

## 部署接入

```sh
SONRAI_PLUGIN_COMMUNITY_INDEX_URL=https://cdn.jsdelivr.net/gh/nifanle7/sonrai-community-plugins@main/community.json
# 或直连 raw：https://raw.githubusercontent.com/nifanle7/sonrai-community-plugins/main/community.json
```

留空时不显示社区分区；离线时服务端自动回退到已缓存索引或内嵌官方索引。

## 校验

```sh
node scripts/validate.mjs community.json  # 或在本仓库 PR 中由 validate.yml 自动校验
```
