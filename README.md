# 织物 下载仓库

织物（Zhiwu）Windows 桌面应用的公开下载仓库：安装包、校验和与自动更新源。应用本身在私有仓库开发，本仓库只放产物。

## 下载

到 [Releases](../../releases) 页面下载最新的 `zhiwu-X.Y.Z-setup.exe`，双击安装即可（无需管理员权限以外的操作；首次运行如被 Windows SmartScreen 拦截，选择「仍要运行」——应用未做代码签名）。

## 校验

每个 Release 附带 `SHA256SUMS.txt`。在 PowerShell 中：

```powershell
Get-FileHash .\zhiwu-0.1.23-setup.exe -Algorithm SHA256
```

与 `SHA256SUMS.txt` 中的哈希比对一致即为完整文件。

## 自动更新

已安装 织物 v0.1.23+ 的应用会在启动时读取本仓库根目录的 `latest.json`。发现新版本时仅提示并提供下载链接，不会静默下载或安装（应用未签名，静默替换可执行文件存在安全风险）。

也可以手动检查：菜单 → 关于织物 → 检查更新。

`latest.json` 格式：

```json
{
  "version": "0.1.23",
  "url": "https://github.com/JasonWod/zhiwu-releases/releases/download/v0.1.23/zhiwu-0.1.23-setup.exe",
  "notes": "更新说明",
  "publishedAt": "2026-01-01T00:00:00Z"
}
```
