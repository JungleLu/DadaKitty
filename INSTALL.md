# 安装说明

## 推荐方式：NSIS 安装包

下载并运行：

`DadaKitty_5.1.9_x64-setup.exe`

安装流程：

1. 选择安装语言
2. 选择安装目录
3. 在“关注作者”页面点击“复制”
4. 将复制的口令粘贴到输入框
5. 口令与提示完全一致后，“安装”按钮才会启用
6. 完成安装并启动 DadaKitty

安装器不支持 `/S` 静默安装或 `/P` 被动安装；使用这些参数会直接退出，不写入文件或注册表。

## macOS 安装

1. 下载 `DadaKitty_5.1.9_universal.dmg`
2. 打开 DMG，将 DadaKitty 拖入“应用程序”
3. 当前版本未公证；首次打开如被 Gatekeeper 拦截，请右键 DadaKitty 选择“打开”
4. macOS 版没有安装向导和口令页，直接启动即可

## 卸载

在 Windows 设置 → 应用 → 已安装的应用中找到 DadaKitty 并卸载。  
如果从安装器维护页选择“卸载”，卸载完成后安装器会直接退出，不会继续进入安装流程。

## 校验安装包

发布页同时提供 `SHA256SUMS.txt`。可以在 PowerShell 中校验：

```powershell
Get-FileHash .\DadaKitty_5.1.9_x64-setup.exe -Algorithm SHA256
```

将结果与 `SHA256SUMS.txt` 中的值对比。
