**TimeCode Studio** 是给行车记录仪 / 监控视频加**时间码 OSD** 并拼接导出的桌面工具，
为特斯拉 TeslaCam 设计，兼容一切「文件名里带拍摄时间」的监控视频。

- 官网（README）：<https://github.com/WhuEven/Tesla_TimeCodeStudio>
- 下载：<https://github.com/WhuEven/Tesla_TimeCodeStudio/releases/latest>
- 问题反馈：<https://github.com/WhuEven/Tesla_TimeCodeStudio/issues>

## 功能一览

- 从文件名自动解析拍摄时间（`2026-10-29_19-03-40-front.mp4`），OSD 随播放跳动
- 内置 5×7 点阵监控字体（程序现场生成，无版权问题），可加地点副行、半透明底板
- 任选片段拼接 / 调序 / 截取（单时间轴上拖入出点、可播放预览）
- 帧精确拼接：入出点吸附帧边界，拼接点不丢帧、不重复帧
- 单次编码导出，可选分辨率 / 编码器 / 码率，实时预估体积

## 文档目录

| 页面 | 内容 |
|---|---|
| [[安装与首次运行]] | 下载哪种包、Gatekeeper 提示、源码运行 |
| [[使用指南]] | 导入、截取对话框、拼接、OSD 样式、导出参数 |
| [[时间码与帧精度原理]] | 为什么锚定文件名、为什么按帧边界吸附 |
| [[常见问题]] | 时间不准、没有声音、Intel Mac、码率偏差等 |
| [[开发与发布]] | 代码结构、构建、测试、发版流程 |

## 快速上手（30 秒版）

1. 到 [Releases](https://github.com/WhuEven/Tesla_TimeCodeStudio/releases/latest) 下载
   `TimeCodeStudio-<版本>-macOS-arm64.zip`
2. 解压，把 **TimeCode Studio.app** 拖进「应用程序」
3. 首次打开：右键图标 → 打开 → 仍要打开
4. 把 U 盘里的 `TeslaCam/SavedClips/日期` 文件夹拖进窗口 → 设置样式 → 导出
