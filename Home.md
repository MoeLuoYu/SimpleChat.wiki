# Welcome to the SimpleChat wiki!
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/Version-2.0-green.svg)](https://github.com/moeluoyu/SimpleChat)
[![Platform](https://img.shields.io/badge/Platform-Spigot%2FBukkit-orange.svg)](https://www.spigotmc.org/)

一个简单而强大的Minecraft聊天插件，支持跨服聊天、私聊系统、@提及功能和丰富的聊天格式化选项。

## ✨ 主要特性

- 🌐 **跨服聊天** - 通过Redis实现多服务器之间的聊天通信
- 💬 **私聊系统** - 支持玩家之间的私密消息交流
- 📢 **@提及功能** - 在聊天中@其他玩家并通知他们
- 🎨 **聊天格式化** - 自定义聊天格式，支持颜色、样式和交互元素
- 🔗 **链接检测** - 自动识别聊天中的链接并提供点击功能
- 🔢 **号码检测** - 自动识别聊天中的电话号码并提供复制功能
- 📊 **变量系统** - 支持多种内置变量和PlaceholderAPI集成
- ⚙️ **高度可配置** - 丰富的配置选项满足各种服务器需求

## 📖 文档导航

### 配置指南
- [基础配置](基础配置) - 了解插件的基本配置选项
- [聊天格式](聊天格式) - 自定义聊天格式的详细说明
- [变量系统](变量系统) - 了解如何使用和创建自定义变量
- [@提及功能](@提及功能) - 配置和使用@提及功能
- [私聊系统](私聊系统) - 配置和使用私聊功能
- [Redis跨服聊天](Redis跨服聊天) - 配置和使用跨服聊天功能
- [链接与号码检测](链接与号码检测) - 配置和使用链接与号码检测功能

### 常见问题

- [常见问题](常见问题) - 常见问题解答

## 🚀 快速开始

1. 下载最新版本的SimpleChat插件
2. 将插件文件放入服务器的`plugins`目录
3. 重启服务器或使用`/reload`命令加载插件
4. 根据需要修改`plugins/SimpleChat/config.yml`配置文件
5. 使用`/simplechat reload`命令重新加载配置

## 📋 命令和权限

| 命令 | 描述 | 权限 |
|------|------|------|
| `/simplechat reload` | 重新加载配置文件 | `simplechat.admin` |
| `/simplechat help` | 显示帮助信息 | `simplechat.admin` |
| `/simplechat about` | 显示插件信息 | `simplechat.admin` |
| `/msg <玩家> <消息>` | 发送私聊消息 | 无 |
| `/reply <消息>` | 回复私聊消息 | 无 |
| `/say <消息>` | 使用/say命令发布消息 | 无 |

## 🔗 链接

- [MineBBS页面](https://www.minebbs.com/resources/simplechat-papi.14058/)
- [SpigotMC页面](https://www.spigotmc.org/resources/simplechat.130292/)
- [问题反馈](https://github.com/moeluoyu/SimpleChat/issues)

## 📄 许可证

本项目采用MIT许可证 - 查看[LICENSE](https://github.com/MoeLuoYu/SimpleChat/blob/main/LICENSE)文件了解详情。

## 🤝 贡献

欢迎提交Issue和Pull Request来帮助改进这个插件！

---