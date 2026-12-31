# 搜图神器Lite（Soutu-ohos）侧载发布

鸿蒙原生客户端（ArkTS / ArkUI），包名 `com.hmos.soutulite`，应用名「搜图神器Lite」。

## 下载

侧载安装包见 [Releases](https://github.com/muleos/Soutu-ohos-release/releases)。

- 最新版本：v2.5.15（versionCode 2005015，unsigned HAP，需自行签名安装）
- 更新内容：
  - 首页「热门搜索」专题内容移至搜索页：搜索历史/热门搜索词卡片下方，按热门搜索专题同款双列卡片排版展示官方 `/v2/album/list` 热门搜索图集，支持上拉加载更多
  - 首页移除「热门搜索」专题标题与内容
  - 专题页与搜索页的热门搜索卡片点击同步官方网页版逻辑：按 `hotSearchWord || name` 跳转对应关键词的搜索结果页

历史版本：v2.5.14（顶栏透明轻模糊）、v2.5.13（搜索框透明模糊玻璃）、v2.5.12（HDS 搜索框布局）、v2.5.10（搜索页官方排版重构）、v2.5.9（详情页底部互动栏官方 share/save 图标）及更早版本见 Releases。

源码仓库（私有）：[muleos/Soutu-ohos](https://github.com/muleos/Soutu-ohos)
