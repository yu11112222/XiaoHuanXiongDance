# 小浣熊桌面舞 🦝

让 Windows 桌面上的图标动起来，拼成一个小人，跟着电脑正在播放的音乐跳「小浣熊舞」。

点一下 **开始蹦迪**，你桌面上的文件和软件图标会聚成一个小人，跟着音乐的节奏扭动。音乐越快，跳得越快；按 `Esc`，所有图标瞬间回到原位。

## 🦝 特色

- **小浣熊跳舞**：图标小人复现一段真人小浣熊舞的动作（动作捕捉）
- 🎵 **跟着音乐跳**：听电脑正在播的声音（网易云、抖音、浏览器都行），不用麦克风
- 🎯 **用你自己的图标**：桌面上有什么就用什么
- 🔒 **绝不动你的文件**：不删除、不改名、不移动任何东西；退出后桌面恢复原样
- 💻 一个 exe，不用安装，不需要管理员权限

## 📥 下载

见本仓库 [Releases](https://github.com/) 页面，下载 `XiaoHuanXiongDance.exe`。

- 需要 64 位的 Windows 10（1809 或更新）或 Windows 11。
- 文件自带运行库，**不用**另外装 .NET。

> 第一次打开如果 Windows 弹出「已保护你的电脑」，这是因为它没买微软的数字签名（免费开源软件的正常现象），不是有问题。点 **更多信息** → **仍要运行** 即可。

## 🕹 怎么玩

1. 双击 `XiaoHuanXiongDance.exe`，屏幕左下角会出现一个小控制窗口。
2. 点 **开始蹦迪**。
3. 用任意软件放首歌，图标小人就开始跳。
4. **随时按 `Esc` 恢复桌面**。

控制窗口里的滑块：

| 控件 | 作用 |
|------|------|
| 速度 | 舞步快慢 |
| 幅度 | 动作大小（越大手脚挥得越开） |
| 数量 | 多少个图标跳舞 |

## 📝 关于本项目

**本项目是基于 [DesktopDance](https://github.com/jiafufang63-cpu/DesktopDance)（作者 [Jennifer Fang](https://github.com/jiafufang63-cpu)）的改编版本。**

主要改动：

- 软件名改为「小浣熊桌面舞」，图标替换为小浣熊
- 只保留「小浣熊跳舞」一种模式，删除了列队 / 律动 / 自由三种模式
- 将篮球动作数据替换为一段真人小浣熊舞的动作捕捉数据
- 精简了代码，移除了内部自检 / 测试工具

原项目采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可证，本项目沿用同一许可证：**个人和非商业用途免费使用、修改、分享，需保留署名和许可说明；不得用于任何商业用途。**

## 🛠 从源码构建

需要 [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)：

```
dotnet publish windows/DesktopDance.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:EnableCompressionInSingleFile=true -o publish
```

生成的 `publish\XiaoHuanXiongDance.exe` 就是成品。