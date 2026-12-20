# 爻官方插件仓库

**Yao Official Plugin Store** — 爻官方插件的清单、文档与安装包托管仓库。

- 应用内入口：`插件 → 插件商店`（联网读取根目录 [`marketplace.json`](./marketplace.json)）
- 仓库地址：<https://github.com/Zycyu12/yao.plugin-store>
- 法律与下架说明：[`DISCLAIMER.md`](./DISCLAIMER.md)

## 仓库结构

```text
.
├── README.md                 # 仓库导航（本文件）
├── DISCLAIMER.md             # 仓库级托管声明、免责声明与侵权通知流程
├── marketplace.json          # 插件商店清单：版本、下载地址、SHA-256、许可与文档索引
└── plugins/
    └── <plugin.id>/          # 每个插件独立目录，可单独新增、更新或移除
        ├── README.md         # 插件功能、权限与使用说明
        ├── LICENSE           # 该插件代码的许可协议
        ├── THIRD_PARTY_NOTICES.md  # 该插件涉及的第三方版权、来源与修改说明
        ├── licenses/         # 第三方许可全文（如适用）
        └── icon.webp         # 商店列表图标
```

插件安装包（ZIP）托管在 **GitHub Releases**，每个插件使用独立版本标签；`marketplace.json` 中记录文件大小、SHA-256 与下载地址。应用下载后会校验哈希，并安装到应用内部插件目录；用户需要时可以手动导出 ZIP 到任意目录。

## 插件列表

| 插件 ID | 名称 | 版本 | 许可摘要 | 详细声明 |
| --- | --- | --- | --- | --- |
| `official.pet` | 大肥鱼桌宠 | `1.0.0` | 插件部分代码原创并采用 MIT；角色与动画素材来自 DSH Pet / DSH 大肥鱼悬浮窗，采用 CC BY-NC-SA 4.0（**仅素材非商用**） | [`plugins/official.pet/README.md`](./plugins/official.pet/README.md) · [`LICENSE`](./plugins/official.pet/LICENSE) · [`THIRD_PARTY_NOTICES.md`](./plugins/official.pet/THIRD_PARTY_NOTICES.md) |
| `official.test-kit` | 权限与控件测试台 | `1.0.0` | 插件代码为原创，不含第三方素材，采用 MIT 协议 | [`plugins/official.test-kit/README.md`](./plugins/official.test-kit/README.md) · [`LICENSE`](./plugins/official.test-kit/LICENSE) · [`THIRD_PARTY_NOTICES.md`](./plugins/official.test-kit/THIRD_PARTY_NOTICES.md) |

## 许可提示（请先阅读）

本仓库**不适用单一的仓库级开源许可证**。每个插件都是独立作品，可能包含原创代码、第三方开源代码和第三方素材，授权范围以该插件目录内的 `LICENSE`、`THIRD_PARTY_NOTICES.md` 及 `licenses/` 为准。

- 使用、修改或再分发任何插件前，请先阅读对应插件目录下的许可与声明文件。
- 第三方代码、角色形象与动画素材的权利仍归原作者所有；本项目不主张相关第三方素材的所有权，也不代表其作者或任何品牌方的官方背书。
- 涉及第三方的角色形象与动画素材按该插件 `THIRD_PARTY_NOTICES.md` 所列许可分别授权；非商业限制仅适用于对应素材部分，不改变插件原创代码的 MIT 授权。
- 本仓库仅提供免费、非商业性的插件托管与分发，不构成法律意见，也不对第三方内容作任何明示或默示担保。完整条款见 [`DISCLAIMER.md`](./DISCLAIMER.md)。

如发现侵权、权利归属错误或需要下架内容，请按 [`DISCLAIMER.md`](./DISCLAIMER.md) 中的通知流程联系维护者；紧急版权投诉也可直接通过 GitHub 的 DMCA 流程提交。