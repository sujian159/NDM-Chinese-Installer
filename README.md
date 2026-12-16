# Neat Download Manager 中文汉化安装包

把免费的下载器 **Neat Download Manager（NDM）** 的界面汉化成简体中文，并附官方安装程序与 Chrome 扩展。

## 压缩包内容

| 文件 | 说明 |
| --- | --- |
| `NeatDM_setup.exe` | NDM 官方原版安装程序（v1.4.24，来自 neatdownloadmanager.com） |
| `Neat Download Manager 汉化安装包.exe` | 中文汉化一键安装器（内置汉化后的 NeatDM.exe，1.71 MB） |
| `谷歌浏览器插件\cpcifbdmkopohnnofedkjghjiclmhdah_1.9.92_chrome.zzzmh.cn.crx` | NDM 官方 Chrome 扩展（用于接管浏览器下载） |
| `谷歌浏览器插件\安装说明.txt` | 扩展安装说明 |

## 汉化是怎么做的

NDM 没有官方语言包，也不支持第三方语言文件加载（网上流传的"汉化版"基本都是替换成旧版本的 exe）。本项目的做法是：

- 在**官方原版 1.4.24** 的 `NeatDM.exe` 上就地替换界面文本，共 **260 处**；
- 所有界面字符串都是 UTF-16 宽字符，采用**等长替换**（中文后补 `\0`），不改变程序结构、不改变版本号、不动下载引擎与任何逻辑；
- 覆盖范围：主窗口工具栏、左侧分类树、列表列头、设置对话框（常规/密码/代理）、下载属性、关于与更新页、代理认证弹窗，以及各类下载错误提示；
- 保留未翻译的部分：品牌名（Neat Download Manager、Chrome、Firefox 等）、协议名（HTTP / SOCKS / SSL / FTP）、程序内部类名与注册表键，这些本来不该翻。

## 使用方法

1. 先运行 `NeatDM_setup.exe` 安装官方原版 NDM（如果已经装过可跳过）；
2. 完全退出 Neat Download Manager（托盘图标也要退出）；
3. 双击 `Neat Download Manager 汉化安装包.exe`，在 UAC 弹窗点"是"；
4. 安装器会自动把原版备份为 `NeatDM.exe.original.bak`，替换成汉化版并启动中文界面。

## 还原与卸载

- **还原英文原版**：再次双击汉化安装包，它会检测到已汉化并询问，选"是"即恢复原版；
- **完全卸载**：用 Windows"应用和功能"卸载 NDM，或用安装目录里的 `unins000.exe`。

## 注意事项

- NDM **自动更新**会覆盖汉化，更新后重新运行一次汉化安装包即可；
- 汉化后的分类名是中文（视频/音频/文档/应用程序/压缩包/其他）。如果开启了"按类别创建文件夹"，新下载会存进中文名的文件夹；
- 原版 NDM 本身没有数字签名，所以替换不涉及签名失效问题；
- 仅替换界面文字，不改动联网、下载、代理等任何功能，请自行用杀毒软件扫描后使用。

## 版权声明

Neat Download Manager 由 Javad Motallebi 开发并免费提供，版权归原作者所有（<https://www.neatdownloadmanager.com>）。本仓库仅提供界面汉化与打包，**不是**官方发布，与原作者无关。请支持原作者，在其官网下载原版；若原作者提出异议，本仓库将立即删除相关内容。
