# 项目指令（AI 必读）

## APK 上传 / 发布

当用户说“上传 APK”“发布 APK”“换个 APK”之类的话时，直接按下面规则执行，不要再追问版本号：

1. 确认根目录下 `RideLink.apk` 是最新要发布的文件（必要时请用户放入）。
2. 覆盖同名附件发布（**不要**新建带版本号的 tag，**不要**删除 release）：

```powershell
gh release upload apk "RideLink.apk" --clobber
```

若 `gh` 不在 PATH，使用完整路径 `& "C:\Program Files\GitHub CLI\gh.exe"`。

3. 同步把 APK 推到 main 分支根目录：

```powershell
git add RideLink.apk
git commit -m "chore: 更新 RideLink.apk"
git push origin main
```

## 固定下载链接（已印成二维码，绝不可改）

```
https://github.com/senhom-tech/android_apk/releases/download/apk/RideLink.apk
```

- tag 固定为 `apk`，Release 标题「RideLink APK」，附件名固定 `RideLink.apk`
- 禁止使用任何版本号 tag（v1.0.0 之类），禁止使用 `/releases/latest/download/...`（受缓存影响）

## 新电脑首次准备（仅需一次）

```powershell
winget install --id GitHub.cli -e
gh auth login --hostname github.com --git-protocol https --web
```
