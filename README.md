# xdewx TVBox 构建仓库

本仓库从 [xdewx/tvbox](https://github.com/xdewx/tvbox) 拉取源码并构建 APK。
它 fork 自 [j4Uq/TVBoxOSC](https://github.com/j4Uq/TVBoxOSC)；应用源码在
`xdewx/tvbox` 维护，这里维护构建与发布流程。

## 仓库关系

```mermaid
flowchart LR
    cat["CatVodTVOfficial/TVBoxOSC<br/>当前 404"] -->|GitHub fork| app["xdewx/tvbox<br/>应用源码"]
    cat -->|GitHub fork| taka["takagen99/Box<br/>参考版本"]
    lazy["llazyl/TVBox"] -->|GitHub fork| q["q215613905/TVBoxOS<br/>源码同步目标"]
    q -.->|审查更新后合入| app
    j4["j4Uq/TVBoxOSC<br/>构建流程上游"] -->|GitHub fork| builder["xdewx/tvbox-builder"]
    app -->|按提交号检出| builder
    builder --> apk["xdewx TVBox APK"]
```

| 仓库 | 关系或用途 | 是否 404 | Star 数 |
| --- | --- | --- | --- |
| [xdewx/tvbox](https://github.com/xdewx/tvbox) | 自定义应用源码 | 否 | ![Stars](https://img.shields.io/github/stars/xdewx/tvbox?label=stars) |
| [q215613905/TVBoxOS](https://github.com/q215613905/TVBoxOS) | `xdewx/tvbox` 的源码同步目标 | 否 | ![Stars](https://img.shields.io/github/stars/q215613905/TVBoxOS?label=stars) |
| [llazyl/TVBox](https://github.com/llazyl/TVBox) | q215613905 的 GitHub fork 父仓库 | 否 | ![Stars](https://img.shields.io/github/stars/llazyl/TVBox?label=stars) |
| [takagen99/Box](https://github.com/takagen99/Box) | 另一套应用源码；本仓库不构建 | 否 | ![Stars](https://img.shields.io/github/stars/takagen99/Box?label=stars) |
| [j4Uq/TVBoxOSC](https://github.com/j4Uq/TVBoxOSC) | 构建流程上游 | 否 | ![Stars](https://img.shields.io/github/stars/j4Uq/TVBoxOSC?label=stars) |
| [xdewx/tvbox-builder](https://github.com/xdewx/tvbox-builder) | 当前构建仓库 | 否 | ![Stars](https://img.shields.io/github/stars/xdewx/tvbox-builder?label=stars) |
| [CatVodTVOfficial/TVBoxOSC](https://github.com/CatVodTVOfficial/TVBoxOSC) | 早期 fork 父仓库 | 是，当前无法访问 | — |

可访问状态检查于 2026-12-02；Star 徽标显示实时数值。404 不能单独证明仓库被删除、
更名或转为私有。

## 同步与构建

- `xdewx/tvbox` 将 2022 年的原版提交保存在
  [`original-20220718-e8c12d2`](https://github.com/xdewx/tvbox/tree/original-20220718-e8c12d2)
  标签中。[源码同步说明](https://github.com/xdewx/tvbox/blob/main/UPSTREAM.md)
  说明如何通过待审 PR 引入 q215613905 的更新。
- 在 Actions 中手动运行 `Build xdewx TVBox`。任务检查 `xdewx/tvbox/main`，
  按提交号检出源码。默认仅保存构建产物；勾选 `publish` 才会使用
  `tvbox-<提交号>` 标签发布到 Releases。任务不会写入 builder 的 `master`。
- 合入 [j4Uq/TVBoxOSC](https://github.com/j4Uq/TVBoxOSC) 的构建流程更新前应审查差异。
  可在 [j4Uq 的 Fork 列表](https://github.com/j4Uq/TVBoxOSC/forks)查看其他打包仓库。
