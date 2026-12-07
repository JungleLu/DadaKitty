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

## MSI 安装包

`DadaKitty_5.1.9_x64_zh-CN.msi` 适合批量部署，但没有“关注作者”页面，也没有口令校验。

## 卸载

在 Windows 设置 → 应用 → 已安装的应用中找到 DadaKitty 并卸载。  
如果从安装器维护页选择“卸载”，卸载完成后安装器会直接退出，不会继续进入安装流程。

## 校验安装包

发布页同时提供 `SHA256SUMS.txt`。可以在 PowerShell 中校验：

```powershell
Get-FileHash .\DadaKitty_5.1.9_x64-setup.exe -Algorithm SHA256
```

将结果与 `SHA256SUMS.txt` 中的值对比。
