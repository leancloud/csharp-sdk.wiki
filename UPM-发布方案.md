## 发布方案

1. 根据输入 tag（版本号格式 x.y.z）下载指定 Releases，包括 Storage 和 Realtime
2. 在 Unity Project（空 Unity 工程）中，创建 Plugins 目录，导入 Releases 库文件
3. 在 Unity Project 生成 package.json，并赋予版本号
4. 使用 Unity batchMode 方式打开工程，生成对应 .meta 文件（UPM 要求）
5. 将 Unity Project 中 Plugins/，package.json 拷贝至空目录
6. 将目录 push 仓库的指定 tag，如 upm-storage-x.y.z（x.y.z 为版本号）

## 注意

- 由于 travis 使用 Unity 需要序列号激活（不能使用免费版本），暂时先在本地 push
- OpenUPM 暂缓推送