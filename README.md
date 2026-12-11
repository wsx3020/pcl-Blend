**简体中文** | [English](README-EN.md) | [繁體中文](README-ZH_TW.md)

<div align="center">

<img src="Plain Craft Launcher 2/Images/icon.png" alt="Logo" width="96" height="96">

# pcl-Blend

基于 PCL 与 PCL CE 二次开发的 Minecraft 启动器

[![Release](https://img.shields.io/github/v/release/wsx3020/pcl-Blend?style=flat-square&label=release)](https://github.com/wsx3020/pcl-Blend/releases)
[![Issues](https://img.shields.io/github/issues/wsx3020/pcl-Blend?style=flat-square)](https://github.com/wsx3020/pcl-Blend/issues)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](LICENSE)
[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=flat-square)](https://get.dot.net/10)

[下载最新版本](https://github.com/wsx3020/pcl-Blend/releases/latest) ·
[提交问题](https://github.com/wsx3020/pcl-Blend/issues/new/choose) ·
[更新日志](https://github.com/wsx3020/pcl-Blend/releases)

</div>

## 简介

**pcl-Blend** 是基于 [PCL](https://github.com/Meloong-Git/PCL)（原作者 龙腾猫跃）与 [PCL CE](https://github.com/PCL-Community/PCL-CE)（PCL 社区版）二次开发的 Minecraft 启动器，在社区版的基础上继续做界面整理、可用性修补与细节打磨。

- 当前版本：**1.0.0**（上游基线 PCL CE 2.12.1）
- 运行平台：Windows 10 1809 (17763) 及以上，需要 [.NET 10 Desktop Runtime](https://get.dot.net/10)
- 单文件发布，下载后双击即可运行，无需安装

> 本项目为个人维护的非官方分支，与 PCL 官方、PCL CE 团队没有隶属关系。遇到问题请提交到[本仓库](https://github.com/wsx3020/pcl-Blend/issues)，**请不要向上游仓库反馈**。

## 相对上游的主要改动

### 界面与主题

- **统一主题色**：设置页原有的浅色/深色两套「配色」下拉框合并为 11 档主题色卡（天空蓝 / 龙猫蓝 / 死机蓝 / 青色 / 薄荷 / 绿色 / 柠檬 / 橙色 / 红色 / 玫红 / 紫色），由 LCH 色彩空间统一生成全部色板资源，XAML 全部走 `DynamicResource`
- **按壁纸自动取色**：可从自定义背景图里提取主色相当作强调色（可在设置里开关）
- **移除「侧栏位置 / 侧栏功能」设置**：侧栏固定为左侧窄栏，去掉原版/增强两套侧栏与折叠按钮的死代码
- **恢复「软件信息」页**：补回左栏入口与路由，并在「关于」卡片补全致谢名单与 MC 百科入口
- **通知图标修复**：修复通知气泡里图标不显示（描边宽度被误置 0）与 4 个图标资源缺失
- **全屏留白修复**：全屏时不再在左下角露出桌面壁纸
- **资源详情页滚动条统一**：左右两栏都用细滚动条，并消除滚动条与卡片重叠

### 启动与实例

- **文件检查分级**：把「实例文件是否完整」细分为 完整 / 仅缺可选资源 / 缺必需文件 / 实例损坏 四档，缺可选资源时只记日志放行，不再一律拦下
- **取消启动修复**：修复「点了取消但游戏仍被拉起」的竞态
- **启动进度修复**：启动阶段文字改为显示最内层子任务名，进度条平滑度与宽度一并调整
- **解除「必须先登录正版账号」限制**：新建档案时可直接选择 正版 / 第三方 / 离线 三种验证方式，不再强制先绑定微软账号（单个实例上用户自己设置的登录要求仍然保留）

### 其他

- **移除内置 AI 助手**：去掉顶栏入口、右侧面板、报错与存档的「发送给 AI」按钮及 11 个相关配置项
- **联机页修复**：修复点击左栏「服务器」后被弹回联机房间的问题
- **品牌与更新源**：整体更名为 pcl-Blend，更新检查与反馈入口指向本仓库

## 下载

前往 [Releases](https://github.com/wsx3020/pcl-Blend/releases/latest) 下载 `pcl-Blend-v<版本>.exe`。

- 单文件、免安装、双击即用
- 目录内附带自签名证书 `BlendLauncher.cer` 与 `安装证书信任.cmd`；如果想消除「未知发布者」提示，可运行一次脚本把证书装进「受信任的根证书颁发机构」（**仅在你信任本项目时执行**）

## 从源码构建

环境：Windows + [.NET 10 SDK](https://get.dot.net/10)

```powershell
git clone https://github.com/wsx3020/pcl-Blend.git
cd pcl-Blend

# 编译整个解决方案
dotnet build "Plain Craft Launcher 2.slnx" -c Debug -p:Platform=x64

# 打包单文件（Release）
dotnet publish "Plain Craft Launcher 2/Plain Craft Launcher 2.csproj" `
  -c Release -p:Platform=x64 -r win-x64 --self-contained `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -o ./publish
```

产物位于 `./publish`，主程序为 `Plain Craft Launcher 2.exe`。

> 注意：源码中 `Resources/linkd.exe`、`Native/pcl_lab_engine.dll` 等二进制是**编译所需的资源资产**（以 `EmbeddedResource` 打进程序集），不要因为 `.gitignore` 或个人习惯删掉。

## 目录结构

| 路径 | 说明 |
|---|---|
| `Plain Craft Launcher 2/` | 主程序（WPF，.NET 10） |
| `PCL.Core/` | 核心库（配置、网络、生命周期、UI 基础设施等） |
| `PCL.Core.SourceGenerators/` | 配置项的源生成器 |
| `PCL.Core.Test/` | 单元测试 |
| `docs/` | 开发与改造记录文档 |
| `Plain Craft Launcher 2/Resources/` | 首页 Web、实验箱、图标、第三方资源 |

## 许可证

- `Plain Craft Launcher 2/` 目录沿用上游的[《PCL 分发有限许可》](Plain%20Craft%20Launcher%202/LICENCE)
- 其余目录使用 [Apache License 2.0](LICENSE)
- 上游版权归 龙腾猫跃 / PCL 社区（PCL CE）所有；本仓库仅在其基础上修改，并保留全部原始版权声明
- 第三方组件与素材的许可清单见程序内「设置 → 软件信息 → 许可证」以及 `Plain Craft Launcher 2/metadata.json`

## 致谢

- **龙腾猫跃** —— PCL 原作者，没有 PCL 就没有这个项目
- **PCL CE 开发团队（PCL-Community）** —— 社区版的维护者
- **美西螈开发团队** —— PCL CE 分支的前维护团队
- **Verse** —— Verse 启动器项目
- **[MC 百科](https://www.mcmod.cn/)** —— 提供模组名称的中文翻译与相关资料
- **DeepSeek** —— 提供 AI 编码支持
- 以及 PCL / PCL CE 的所有贡献者与反馈者

## 反馈

- Bug / 功能建议：[Issues](https://github.com/wsx3020/pcl-Blend/issues/new/choose)
- 提交问题时请附上 `PCL/Log/` 下对应的日志文件，能大幅提高定位速度
