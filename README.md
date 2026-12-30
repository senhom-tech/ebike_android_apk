# ebike_android_apk

RideLink Android 安装包发布仓库。仓库只对应**一个**部件：`RideLink.apk`，下载地址永久不变；仓库内只保留本说明文件，安装包不进仓库。

## 下载地址

固定链接（**不含版本号，永久不变**，已用于设备仪表二维码）：

```
https://github.com/senhom-tech/ebike_android_apk/releases/download/apk/RideLink.apk
```

无需登录即可下载，始终为最新发布版本。

## 发布规则

- Release tag 固定为 `apk`，标题「RideLink APK」，附件固定命名 `RideLink.apk`
- 不使用任何版本号 tag（如 v1.0.0），避免链接与二维码变化
- 更新时覆盖同名附件，不删除发行版、不删除 tag
- 不使用 `/releases/latest/download/...` 形式，该路径受缓存影响可能指向滞后
- 仓库内不存放 APK 等二进制文件，分发只走 Releases 附件（附件不进 git 历史，仓库体积不会随版本累积）

## 发布流程

1. 准备安装包，文件名必须为 `RideLink.apk`
2. 覆盖上传（发行版与 tag 不删除；发行版不存在时执行首次创建）：

```powershell
gh auth status                                    # 需 senhom-tech 账号且具备 repo 权限
gh release upload apk "RideLink.apk" --clobber    # 覆盖附件
gh release create apk "RideLink.apk" --title "RideLink APK" --notes "最新安装包"   # 仅首次
```

3. 验证：下载地址能拿到新包

## 镜像仓库

- GitHub：<https://github.com/senhom-tech/ebike_android_apk>
- Gitee：<https://gitee.com/senhom-tech/ebike_android_apk>

两个仓库规则一致，仅下载域名与上传方式不同（GitHub 用 `gh` 命令，Gitee 用网页发行版）。
