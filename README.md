# Maoters 商品（测试） · Codex 插件

在 Codex 里搜索、查看、上架和修改 Maoters 店铺的商品。用自己的 Maoters 后台账号登录，能做什么跟后台权限一样。

## 安装

1. Codex → 插件 → 添加市场（Add marketplace），填 `27241040-max/maoters-codex-plugin`，分支填 `staging`
2. 在列表里找到「Maoters 商品（测试）」，点 + 安装
3. 按提示用 Maoters 后台账号登录

也可以在终端里装：

```
codex plugin marketplace add 27241040-max/maoters-codex-plugin --ref staging
codex plugin add maoters@maoters-staging
```

电脑上要装有 Git（Windows 装 Git for Windows）。之前手动添加过 Maoters 服务器的，装好插件后把手动加的那个删掉，免得工具出现两遍。
