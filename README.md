# Notebook Demo

一个使用 SwiftUI + SwiftData 构建的笔记本演示项目。

## 技术栈

- **SwiftUI** - 声明式 UI 框架
- **SwiftData** - 数据持久化框架
- 支持 iOS 和 macOS 双平台

## 项目结构

```
Notebook_Demo/
├── Notebook_Demo/
│   ├── Notebook_DemoApp.swift  # 应用入口，配置 ModelContainer
│   ├── ContentView.swift       # 主界面视图
│   └── Item.swift              # 数据模型
├── Notebook_DemoTests/         # 单元测试
└── Notebook_DemoUITests/       # UI 测试
```

## 功能

- 添加带时间戳的条目
- 滑动删除条目
- 数据本地持久化
- 主从视图布局（适配 iPad/Mac）

## 运行要求

- Xcode 15.0+
- iOS 17.0+ / macOS 14.0+

## 使用方式

1. 使用 Xcode 打开 `Notebook_Demo.xcodeproj`
2. 选择目标设备或模拟器
3. 点击运行 (⌘R)
