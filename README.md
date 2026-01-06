<p align="center">
  <img src="docs/images/logo.png" width="120" alt="V65 Logo">
</p>

<h1 align="center">V65</h1>

<p align="center">
  <b>Android TV 专属代理客户端</b><br>
  专为大屏设计，遥控器轻松操控
</p>

<p align="center">
  <a href="https://v65.me/download"><img src="https://img.shields.io/badge/下载-APK-blue?style=for-the-badge&logo=android" alt="Download APK"></a>
  <a href="https://v65.me"><img src="https://img.shields.io/badge/官网-v65.me-0ea5e9?style=for-the-badge&logo=safari" alt="Website"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-green?style=for-the-badge" alt="License"></a>
</p>

<p align="center">
  <a href="#功能特性">功能特性</a> •
  <a href="#截图展示">截图展示</a> •
  <a href="#下载安装">下载安装</a> •
  <a href="#快速开始">快速开始</a> •
  <a href="#支持协议">支持协议</a>
</p>

---

## 功能特性

<table>
  <tr>
    <td align="center" width="25%">
      <img width="64" src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14/assets/svg/1f4f1.svg"><br>
      <b>短码导入</b><br>
      <sub>手机生成6位码<br>TV端轻松输入</sub>
    </td>
    <td align="center" width="25%">
      <img width="64" src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14/assets/svg/1f3ae.svg"><br>
      <b>遥控器优化</b><br>
      <sub>D-pad 导航设计<br>焦点清晰可见</sub>
    </td>
    <td align="center" width="25%">
      <img width="64" src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14/assets/svg/1f310.svg"><br>
      <b>订阅管理</b><br>
      <sub>一键更新订阅<br>自动同步节点</sub>
    </td>
    <td align="center" width="25%">
      <img width="64" src="https://cdn.jsdelivr.net/gh/twitter/twemoji@14/assets/svg/1f512.svg"><br>
      <b>安全可靠</b><br>
      <sub>基于 Xray-core<br>端到端加密</sub>
    </td>
  </tr>
</table>

## 截图展示

<p align="center">
  <img src="docs/images/screenshot-home.png" width="80%" alt="主界面 - 服务器列表">
</p>

<p align="center">
  <em>主界面 - 服务器列表与连接状态</em>
</p>

<details>
<summary>查看更多截图</summary>

<p align="center">
  <img src="docs/images/screenshot-shortcode.png" width="45%" alt="短码导入">
  <img src="docs/images/screenshot-keyboard.png" width="45%" alt="键盘输入">
</p>

<p align="center">
  <em>短码导入 - 从 v65.me 获取6位转换码</em>
</p>

<p align="center">
  <img src="docs/images/screenshot-settings.png" width="80%" alt="设置页面">
</p>

<p align="center">
  <em>设置页面</em>
</p>

</details>

## 下载安装

### 方式一：官网下载（推荐）

访问 **[v65.me/download](https://v65.me/download)** 下载最新版本 APK。

### 方式二：GitHub Releases

前往 [Releases](https://github.com/dbkever/v65/releases) 页面下载。

### 安装方法

1. **U盘安装**：将 APK 复制到U盘，插入电视，使用文件管理器安装
2. **ADB 安装**：`adb install v65-tv.apk`
3. **第三方应用市场**：部分市场已收录

## 快速开始

### 1. 获取短码

在手机或电脑上访问 **[v65.me](https://v65.me)**：
- 粘贴订阅链接或节点配置
- 点击生成，获得 **6位短码**（3分钟有效）

### 2. TV端导入

1. 打开 V65 应用
2. 选择「添加」→「短码导入」
3. 输入6位短码
4. 确认导入

### 3. 连接使用

选择节点 → 点击连接 → 畅享网络

## 支持协议

| 协议 | 支持状态 |
|------|:--------:|
| VMess | ✅ |
| VLESS | ✅ |
| Trojan | ✅ |
| Shadowsocks | ✅ |
| Socks5 | ✅ |
| HTTP | ✅ |

## 兼容设备

- 小米盒子 / 小米电视
- Google TV / Chromecast
- NVIDIA Shield
- Fire TV Stick
- 其他 Android TV 5.0+ 设备

## 技术栈

- **UI 框架**: Jetpack Compose for TV
- **核心引擎**: Xray-core
- **语言**: Kotlin
- **架构**: MVVM + Clean Architecture

## 相关链接

| 链接 | 说明 |
|------|------|
| [v65.me](https://v65.me) | 官方网站 |
| [v65.me/download](https://v65.me/download) | APK 下载 |
| [v65.me/help](https://v65.me/help) | 帮助中心 |

## 致谢

本项目基于以下开源项目：

- [v2rayNG](https://github.com/2dust/v2rayNG) - 核心架构参考
- [Xray-core](https://github.com/XTLS/Xray-core) - 代理内核

## 免责声明

本软件仅供学习交流使用，请遵守当地法律法规。开发者不对使用本软件产生的任何后果负责。

## License

[GPL-3.0](LICENSE)

---

<p align="center">
  <sub>Made with ❤️ for Android TV users</sub>
</p>
