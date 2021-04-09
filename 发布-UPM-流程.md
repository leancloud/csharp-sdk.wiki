1. 先发布 Releases，见 [发布流程](https://github.com/leancloud/csharp-sdk/wiki/%E5%8F%91%E5%B8%83%E6%96%B0%E7%89%88%E6%B5%81%E7%A8%8B)
2. 创建 upm 目录，拉取 upm 分支，目录结构如下：（需要生成 UnityProject 需要的 .meta 文件）
```sh
upm
 ├─ package.json
 └─ packages
     ├─ com.leancloud.storage
     └─ com.leancloud.realtime
```
3. 切换 upm 分支，将 upm 目录推送至 remote
4. 增加 tag=1.0.0-upm 并推送至 remote