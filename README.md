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

## Gitee 用 OpenAPI 发布（可选，免网页手工）

Gitee 侧同样可以用 API 上传，需要账号 `senhom-tech` 的私人令牌（`projects` 权限，向项目负责人索取；生成入口 <https://gitee.com/profile/personal_access_tokens>）。

```powershell
$env:GITEE_TOKEN = "<私人令牌>"

# 1) 验证身份，应返回 login 为 senhom-tech
curl.exe -s "https://gitee.com/api/v5/user?access_token=$env:GITEE_TOKEN"

# 2) 查发行版数字 id
curl.exe -s "https://gitee.com/api/v5/repos/senhom-tech/ebike_android_apk/releases?access_token=$env:GITEE_TOKEN"

# 3) 首次创建发行版（tag 固定 apk，默认分支 master）
curl.exe -s -X POST "https://gitee.com/api/v5/repos/senhom-tech/ebike_android_apk/releases" -F "access_token=$env:GITEE_TOKEN" -F "tag_name=apk" -F "name=RideLink APK" -F "target_commitish=master"

# 4) 列出该发行版附件，取附件 id（当前发行版 id 为 1546429）
curl.exe -s "https://gitee.com/api/v5/repos/senhom-tech/ebike_android_apk/releases/1546429/attach_files?access_token=$env:GITEE_TOKEN"

# 5) 覆盖发布＝先删旧附件（返回 204），再传同名文件（返回 201），顺序不能反
curl.exe -s -X DELETE "https://gitee.com/api/v5/repos/senhom-tech/ebike_android_apk/releases/1546429/attach_files/<附件id>?access_token=$env:GITEE_TOKEN"
curl.exe -s -X POST "https://gitee.com/api/v5/repos/senhom-tech/ebike_android_apk/releases/1546429/attach_files" -F "access_token=$env:GITEE_TOKEN" -F "file=@RideLink.apk;filename=RideLink.apk"
```

要点：

- 附件接口只认数字 `release_id`，把 tag 填进路径（如 `/releases/apk/attach_files`）会返回 404/500
- 同名附件**不会覆盖**，会变成两个同名附件，固定地址可能取到新传的那个，所以覆盖发布必须「先删旧附件，再传同名文件」
- 首次创建发行版时 Gitee 会自动附带 `apk.zip` / `apk.tar.gz` 源码包，属正常现象，不影响固定地址

## 镜像仓库

- GitHub：<https://github.com/senhom-tech/ebike_android_apk>
- Gitee：<https://gitee.com/senhom-tech/ebike_android_apk>

两个仓库规则一致，仅下载域名与上传方式不同（GitHub 用 `gh` 命令，Gitee 用网页发行版或上面的 OpenAPI 方式）。
