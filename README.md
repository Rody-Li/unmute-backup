# Unmute backup

这是本地 Unmute Windows 安装目录的私有备份，便于更换电脑后恢复使用。完整安装包作为 GitHub Release 附件保存。

## 安装教程（Windows）

### 1. 下载备份

打开本仓库的 Releases，下载最新版本中的 `unmute-backup-v2026.12.14.zip`。

### 2. 解压

将压缩包解压到本地目录，例如 `C:\Tools\Unmute\`。不要只解压出单个 EXE，程序需要同目录下的 DLL、模型、语言资源和 FFmpeg 文件。

### 3. 启动

双击 `MeetingAudioAgent.App.exe`，或在 PowerShell 中运行：

```powershell
.\MeetingAudioAgent.App.exe
```

如果程序提示缺少系统组件，先安装对应的 Windows 桌面运行库和 WebView2 Runtime。

### 4. 更新备份

以后在原电脑更新了安装目录，重新生成压缩包并上传到 Releases，建议使用新的版本号，例如 `v2026.12.15`。

## 备份范围

备份包含程序、模型、依赖、语言资源、FFmpeg 组件和许可证文件。运行日志、`.bak` 临时恢复文件、数据库和本机用户数据不包含在备份中；这些内容通常与具体电脑或账号绑定，不适合随安装包迁移。
