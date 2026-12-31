# 搜图神器Lite（Soutu-ohos）侧载发布

鸿蒙原生客户端（ArkTS / ArkUI），包名 `com.hmos.soutulite`，应用名「搜图神器Lite」。

## 下载

侧载安装包见 [Releases](https://github.com/muleos/Soutu-ohos-release/releases)。

- 最新版本：v2.5.12（versionCode 2005012，unsigned HAP，需自行签名安装）
- 更新内容：
  - 搜索页顶部搜索框改为官方 HDS 沉浸光感样式（API 26+ `uiMaterial.ImmersiveMaterial` + `systemMaterial`，低版本 Legacy 磨砂降级）：左侧独立玻璃圆形返回钮，右侧单条玻璃搜索胶囊，胶囊内依次为放大镜、输入框、清空钮、浅色竖向分隔线和蓝色「搜索」按钮，不再使用实底胶囊和胶囊外独立搜索文字
  - 搜索页顶栏玻璃同步调轻更通透；搜索结果页排序「综合排序 / 最新 / 最热」与频道 Tab 统一为 PillChip 玻璃胶囊样式
  - 保留搜索结果六频道（综合 / 手机壁纸 / 电脑壁纸 / 头像 / 表情包 / 动图）与联想、历史、热门搜索分区

历史版本：v2.5.10（搜索页官方排版重构）、v2.5.9（详情页底部互动栏官方 share/save 图标）、v2.5.4 及更早版本见 Releases。

源码仓库（私有）：[muleos/Soutu-ohos](https://github.com/muleos/Soutu-ohos)
