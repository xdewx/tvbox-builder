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

## Git 提交祖先关系

下图是 2026-12-02 的提交快照。箭头表示**祖先 → 后代**，中间提交已省略；
除标明的单个自有提交外，不表示两个节点是直接相邻的父子提交。

```mermaid
flowchart LR
    subgraph app_history[应用源码提交链]
        old["e8c12d2<br/>原版标签 / xdewx 旧 main"]
        common["0377c2d<br/>llazyl 与 q215613905 的共同祖先"]
        ll["9d41bf6<br/>llazyl/main"]
        q["89ec1b7<br/>q215613905/main"]
        taka["258a5fe<br/>takagen99/main"]
        own["196768a<br/>xdewx/tvbox/main"]
        old -->|中间提交省略| common
        old -->|独立演进| taka
        common -->|独立演进| ll
        common -->|独立演进| q
        q -->|快进后新增同步配置| own
    end
    subgraph builder_history[构建仓库提交链]
        j4head["4d3cbb3<br/>j4Uq/master 共同提交"]
        ownbuilder["7482d1a<br/>xdewx/tvbox-builder/master"]
        j4head -->|自有构建与文档提交| ownbuilder
    end
```

`xdewx/tvbox` 的旧 `main` 是 q215613905 的祖先，所以当时可以执行 `--ff-only`
快进。两仓库现在各自演进，后续通过 PR 审查合入。GitHub 的 fork 父仓库
与 Git 提交祖先是两种不同的关系。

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
- 要更新本仓库的打包流程，打开
  [Actions · Propose builder upstream updates](https://github.com/xdewx/tvbox-builder/actions/workflows/propose-upstream.yml)，
  点击 **Run workflow**。工作流每周也会检查 j4Uq 的新提交；有更新时只创建待审 PR，
  不自动合并或强推 `master`。
- 本仓库页面的 **Sync fork** 按钮指向 j4Uq。正常的 **Update branch** 会合入上游提交，
  有冲突时 GitHub 会要求通过 PR 解决。为保留自定义构建逻辑，建议使用上面的 PR 入口，
  合并前检查构建来源是否仍为 `xdewx/tvbox`、发布是否仍需手动勾选，以及是否引入强推。
- 在 Actions 中手动运行 `Build xdewx TVBox`。任务检查 `xdewx/tvbox/main`，
  按提交号检出源码。默认仅保存构建产物；勾选 `publish` 才会使用
  `tvbox-<提交号>` 标签发布到 Releases。任务不会写入 builder 的 `master`。
- 当前 `master` 尚无分支保护规则；同步工作流不会覆盖已有提交，但不能阻止有写权限的人
  手动强推或删除分支。可在 [j4Uq 的 Fork 列表](https://github.com/j4Uq/TVBoxOSC/forks)
  查看其他打包仓库。
