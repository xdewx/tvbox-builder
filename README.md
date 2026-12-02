# xdewx TVBox 构建仓库

本仓库从 [xdewx/tvbox 的 `custom` 分支](https://github.com/xdewx/tvbox/tree/custom)
拉取源码并构建 APK。
它 fork 自 [j4Uq/TVBoxOSC](https://github.com/j4Uq/TVBoxOSC)；应用源码在
`xdewx/tvbox` 维护，这里维护构建与发布流程。默认分支 `custom` 保存自用构建配置；
`master` 只跟踪 j4Uq 的同名分支。

## 仓库关系

```mermaid
flowchart LR
    cat["CatVodTVOfficial/TVBoxOSC<br/>当前 404"] -->|GitHub fork| legacy["xdewx/tvbox-legacy<br/>旧仓库完整历史"]
    cat -->|GitHub fork| taka["takagen99/Box<br/>参考版本"]
    lazy["llazyl/TVBox"] -->|GitHub fork| q["q215613905/TVBoxOS<br/>源码同步目标"]
    q -->|GitHub fork| app["xdewx/tvbox<br/>main 跟踪上游"]
    legacy -.->|自有提交迁入| custom["xdewx/tvbox:custom<br/>定制源码"]
    app -->|审查后合并上游更新| custom
    j4["j4Uq/TVBoxOSC<br/>构建流程上游"] -->|GitHub fork| builder["xdewx/tvbox-builder"]
    builder --> bm["master<br/>上游跟踪分支"]
    builder --> bc["custom<br/>默认构建分支"]
    j4 -->|Sync fork| bm
    bm -->|审查后合并| bc
    custom -->|按提交号检出| bc
    bc --> apk["xdewx TVBox APK"]
```

## Git 提交祖先关系

下图是 2026-12-02 迁移时的提交快照。箭头表示**祖先 → 后代**，中间提交已省略；
不表示两个节点必然是直接相邻的父子提交。新 fork 的 `main` 与 q215613905
当时指向同一个提交。

```mermaid
flowchart LR
    subgraph app_history[应用源码提交链]
        old["e8c12d2<br/>legacy 原版标签"]
        common["0377c2d<br/>llazyl 与 q215613905 的共同祖先"]
        ll["9d41bf6<br/>llazyl/main"]
        q["89ec1b7<br/>q215613905/main = 新 tvbox/main"]
        taka["258a5fe<br/>takagen99/main"]
        own["81a67f4<br/>旧 tvbox/main"]
        custom["18fd5e9<br/>新 tvbox/custom"]
        old -->|中间提交省略| common
        old -->|独立演进| taka
        common -->|独立演进| ll
        common -->|独立演进| q
        q -->|快进后新增自有提交| own
        own -->|迁移文档提交| custom
    end
    subgraph builder_history[构建仓库提交链]
        j4head["4d3cbb3<br/>j4Uq/master 共同提交"]
        ownbuilder["68e306b<br/>builder 迁移前 master / 新 custom 祖先"]
        j4head -->|自有构建与文档提交| ownbuilder
    end
```

旧仓库的 `main` 继承了 q215613905 的源码提交，因此自有提交可以原样迁到
新 fork 的 `custom`。新 fork 的 `main` 独立跟踪 q215613905，`custom` 经 PR
合入更新。builder 的旧 `master` 也是 j4Uq 的后代；迁移后自有提交保留在
`custom`，新 `master` 从 j4Uq 当前提交创建。GitHub 的 fork 父仓库与 Git
提交祖先是两种不同的关系。

| 仓库 | 关系或用途 | 是否 404 | Star 数 |
| --- | --- | --- | --- |
| [xdewx/tvbox](https://github.com/xdewx/tvbox) | q215613905 的新 fork；`custom` 为自用源码 | 否 | ![Stars](https://img.shields.io/github/stars/xdewx/tvbox?label=stars) |
| [xdewx/tvbox-legacy](https://github.com/xdewx/tvbox-legacy) | 原 CatVod fork；保留完整历史和原版标签 | 否 | ![Stars](https://img.shields.io/github/stars/xdewx/tvbox-legacy?label=stars) |
| [q215613905/TVBoxOS](https://github.com/q215613905/TVBoxOS) | `xdewx/tvbox` 的源码同步目标 | 否 | ![Stars](https://img.shields.io/github/stars/q215613905/TVBoxOS?label=stars) |
| [llazyl/TVBox](https://github.com/llazyl/TVBox) | q215613905 的 GitHub fork 父仓库 | 否 | ![Stars](https://img.shields.io/github/stars/llazyl/TVBox?label=stars) |
| [takagen99/Box](https://github.com/takagen99/Box) | 另一套应用源码；本仓库不构建 | 否 | ![Stars](https://img.shields.io/github/stars/takagen99/Box?label=stars) |
| [j4Uq/TVBoxOSC](https://github.com/j4Uq/TVBoxOSC) | 构建流程上游 | 否 | ![Stars](https://img.shields.io/github/stars/j4Uq/TVBoxOSC?label=stars) |
| [xdewx/tvbox-builder](https://github.com/xdewx/tvbox-builder) | `master` 跟踪 j4Uq；默认 `custom` 构建 tvbox/custom | 否 | ![Stars](https://img.shields.io/github/stars/xdewx/tvbox-builder?label=stars) |
| [CatVodTVOfficial/TVBoxOSC](https://github.com/CatVodTVOfficial/TVBoxOSC) | 旧仓库的 fork 父仓库 | 是，当前无法访问 | — |

可访问状态检查于 2026-12-02；Star 徽标显示实时数值。404 不能单独证明仓库被删除、
更名或转为私有。

## 同步与构建

- 旧仓库将 2022 年的原版提交保存在
  [`original-20220718-e8c12d2`](https://github.com/xdewx/tvbox-legacy/tree/original-20220718-e8c12d2)
  标签中。新仓库默认显示 `custom`；同步源码时先切换到
  [`main` 分支](https://github.com/xdewx/tvbox/tree/main)，确认分支后使用
  **Sync fork → Update branch** 跟踪 q215613905，再从 `main` 向 `custom`
  提 PR，审查后合入。
- 要更新打包流程，先打开本仓库的 [`master` 分支](https://github.com/xdewx/tvbox-builder/tree/master)，
  确认分支选择器显示 `master`，再点击 **Sync fork → Update branch**。
  仓库首页默认显示 `custom`，不要在该页面直接同步，也不要使用 **Discard commits**。
  同步 `master` 后，打开[比较页面](https://github.com/xdewx/tvbox-builder/compare/custom...master)，
  创建以 `custom` 为 base、`master` 为 compare 的 PR。
  合并前检查构建来源仍为 `xdewx/tvbox/custom`、发布仍需手动勾选，
  以及工作流权限和构建行为。
- 在 Actions 中手动运行 `Build xdewx TVBox`。任务检查 `xdewx/tvbox/custom`，
  按提交号检出源码。默认仅保存构建产物；勾选 `publish` 才会使用
  `tvbox-<提交号>` 标签发布到 Releases。任务不会写入 builder 的 `master`。
- 当前两个分支尚无分支保护规则；正常同步和合并保留提交历史，但不能阻止有写权限的人
  手动强推或删除分支。可在 [j4Uq 的 Fork 列表](https://github.com/j4Uq/TVBoxOSC/forks)
  查看其他打包仓库。
