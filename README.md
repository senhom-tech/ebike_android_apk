# android_apk

RideLink Android 安装包发布仓库。

## 下载

固定链接（**不含版本号，长期有效**，已用于设备仪表二维码）：

```
https://github.com/senhom-tech/android_apk/releases/download/apk/RideLink.apk
```

无需登录即可下载，始终为最新发布版本。

## 发布规则

换电脑后按此规则操作，保持链接与二维码不变：

- Release 的 tag 固定为 `apk`，标题「RideLink APK」，附件固定命名 `RideLink.apk`
- 不使用任何版本号 tag（如 v1.0.0），避免链接变化
- 更新 APK 时覆盖同名附件，不删除 release、不删除 tag：

```powershell
gh release upload apk "RideLink.apk" --clobber
```

- 不要使用 `/releases/latest/download/...` 形式，该路径受缓存影响可能指向滞后
- `main` 分支根目录同时保留一份 `RideLink.apk`，可作为备选直链：

```
https://github.com/senhom-tech/android_apk/raw/main/RideLink.apk
```
