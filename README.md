# Unmute backup

这是本地 Unmute Windows 安装目录的私有备份，便于更换电脑后恢复使用。完整安装包作为 GitHub Release 附件保存。

## 安装教程（Windows）

### 1. 下载备份

打开本仓库的 Releases，下载最新版本中的 12 个分卷：`unmute-backup-v2026.12.14.zip.p001` 到 `.p012`。

### 2. 合并分卷

把全部分卷放在同一目录，在 PowerShell 中运行：

```powershell
$parts = Get-ChildItem .\unmute-backup-v2026.12.14.zip.p* | Sort-Object Name
$out = [IO.File]::OpenWrite("unmute-backup-v2026.12.14.zip")
foreach ($p in $parts) { $b = [IO.File]::ReadAllBytes($p.FullName); $out.Write($b, 0, $b.Length) }
$out.Close()
Expand-Archive .\unmute-backup-v2026.12.14.zip -DestinationPath .\Unmute
```

### 3. 启动

双击 `Unmute\MeetingAudioAgent.App.exe`，或在 PowerShell 中运行：

```powershell
.\Unmute\MeetingAudioAgent.App.exe
```

如果程序提示缺少系统组件，先安装对应的 Windows 桌面运行库和 WebView2 Runtime。

## 备份范围

备份包含程序、模型、依赖、语言资源、FFmpeg 组件和许可证文件。运行日志、`.bak` 临时恢复文件、数据库和本机用户数据不包含在备份中。
