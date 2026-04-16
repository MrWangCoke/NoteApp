# NoteApp

一个基于 **Clean Architecture** 思想实现的 Android 记事本应用，使用 **Jetpack Compose** 构建界面，结合 **MVVM**、**Room**、**Hilt**、**Navigation Compose** 和 **Coroutines / Flow** 实现本地笔记的新增、编辑、删除、恢复与排序。

这个项目最初参考了 Philipp Lackner 的 `CleanArchitectureNoteApp` 教程实现，在此基础上完成了现代 Android Studio 环境下的适配与构建升级，能够在当前版本工具链中正常编译运行。

## 项目特性

- 使用 Jetpack Compose 构建声明式 UI
- 基于 Clean Architecture 分层组织代码
- 使用 MVVM 管理页面状态与交互逻辑
- 使用 Room 进行本地数据持久化
- 使用 Hilt 完成依赖注入
- 使用 Navigation Compose 管理页面跳转
- 支持创建、编辑、删除笔记
- 支持撤销删除操作
- 支持按标题、日期、颜色排序
- 支持升序 / 降序切换
- 支持为笔记选择不同颜色

## 功能演示

应用当前包含两个主要页面：

1. 笔记列表页
2. 新增 / 编辑笔记页

### 笔记列表页

- 展示所有本地保存的笔记
- 点击右上角排序按钮展开排序面板
- 支持按 `Title`、`Date`、`Color` 三种方式排序
- 支持 `Ascending` / `Descending` 两种排序方向
- 点击右下角浮动按钮进入新增笔记页
- 点击某条笔记进入编辑页
- 删除笔记后支持 Snackbar 撤销

### 新增 / 编辑页

- 支持输入标题和内容
- 支持在多种预设颜色中选择笔记背景色
- 支持编辑已有笔记
- 支持保存笔记并返回上一页
- 标题或内容不符合要求时会通过 Snackbar 给出提示

## 技术栈

### 开发语言

- Kotlin

### UI

- Jetpack Compose
- Material Design

### 架构

- Clean Architecture
- MVVM

### Jetpack / AndroidX

- Navigation Compose
- Lifecycle ViewModel
- Room
- Hilt Navigation Compose

### 异步与状态管理

- Kotlin Coroutines
- Kotlin Flow

### 依赖注入

- Hilt

## 当前构建环境

该项目已经适配现代 Android 构建工具链，当前配置如下：

- Android Gradle Plugin: `8.9.0`
- Gradle: `8.11.1`
- Kotlin: `1.9.24`
- Compose Compiler: `1.5.14`
- compileSdk: `35`
- targetSdk: `35`
- minSdk: `21`
- Java: `17`

## 项目结构

项目主要代码位于：

```text
app/src/main/java/com/plcoding/cleanarchitecturenoteapp
```

整体采用分层结构：

```text
com.plcoding.cleanarchitecturenoteapp
├── di
│   └── AppModule.kt
├── feature_note
│   ├── data
│   │   ├── data_sourse
│   │   │   ├── NoteDao.kt
│   │   │   └── NoteDatabase.kt
│   │   └── repository
│   │       └── NoteRepositoryImpl.kt
│   ├── domain
│   │   ├── model
│   │   │   └── Note.kt
│   │   ├── repository
│   │   │   └── NoteRepository.kt
│   │   ├── use_case
│   │   │   ├── AddNote.kt
│   │   │   ├── DeleteNote.kt
│   │   │   ├── GetNote.kt
│   │   │   ├── GetNotes.kt
│   │   │   └── NoteUseCases.kt
│   │   ├── util
│   │   │   ├── NoteOrder.kt
│   │   │   └── OrderType.kt
│   └── presentation
│       ├── add_edit_note
│       ├── notes
│       └── util
├── ui
│   └── theme
└── NoteApp.kt
```

## 架构说明

### 1. Presentation 层

负责页面展示、状态管理、用户交互响应。

包括：

- `NotesScreen`：笔记列表界面
- `AddEditNoteScreen`：新增 / 编辑笔记界面
- `NotesViewModel`：管理列表页状态、排序、删除、恢复
- `AddEditNoteViewModel`：管理输入框状态、保存逻辑、颜色切换

这一层只处理 UI 相关逻辑，不直接操作数据库。

### 2. Domain 层

负责业务规则和核心逻辑，是整个项目最稳定的一层。

包括：

- `Note`：笔记实体模型
- `NoteRepository`：仓库接口
- `AddNote` / `DeleteNote` / `GetNote` / `GetNotes`：业务用例
- `NoteOrder` / `OrderType`：排序规则抽象

这一层不依赖 Android UI，实现上更接近纯业务逻辑。

### 3. Data 层

负责具体的数据读取与写入。

包括：

- `NoteDao`：Room 数据访问对象
- `NoteDatabase`：Room 数据库定义
- `NoteRepositoryImpl`：仓库接口的具体实现

这一层把数据库能力封装起来，对上层暴露统一接口。

### 4. DI 层

通过 Hilt 统一管理依赖创建与注入。

`AppModule` 负责提供：

- `NoteDatabase`
- `NoteRepository`
- `NoteUseCases`

## 数据流说明

应用中的一条典型数据流如下：

1. 用户在 Compose 页面上触发操作
2. `ViewModel` 接收事件
3. `ViewModel` 调用 `UseCase`
4. `UseCase` 调用 `Repository`
5. `Repository` 调用 `Dao`
6. `Dao` 操作 Room 数据库
7. 数据通过 `Flow` 回传到 `ViewModel`
8. `ViewModel` 更新状态
9. Compose 根据状态自动重组 UI

这种数据流清晰且容易维护，也有利于后续扩展更多功能。

## 核心模块说明

### Note 实体

笔记对象包含以下字段：

- `title`：标题
- `content`：内容
- `timestamp`：时间戳
- `color`：颜色值
- `id`：主键

同时项目中预置了多种颜色用于创建彩色笔记卡片。

### 排序功能

排序功能通过 `NoteOrder` 和 `OrderType` 组合实现，支持：

- 按标题排序
- 按日期排序
- 按颜色排序
- 升序
- 降序

`GetNotes` 用例会根据当前排序配置对数据库返回的数据进行二次处理。

### 删除与恢复

用户删除笔记后，列表页会弹出 Snackbar，并允许点击 `Undo` 撤销。  
这个逻辑由 `NotesViewModel` 管理，通过暂存最近删除的笔记实现恢复。

## 页面导航

项目采用 Navigation Compose 实现页面切换。

当前定义的主要路由包括：

- `notes_screen`
- `add_edit_note_screen`

其中 `add_edit_note_screen` 支持通过参数传入：

- `noteId`
- `noteColor`

从而实现“新增”和“编辑”共用一个页面。

## 本地数据库设计

项目使用 Room 作为本地存储方案。

### NoteDao 提供的能力

- 查询全部笔记
- 按 id 查询单条笔记
- 插入或更新笔记
- 删除笔记

### NoteDatabase

- 数据库名为：`notes_db`
- 当前数据库版本为：`1`

## 运行项目

### 环境要求

- Android Studio 最新稳定版或较新版本
- JDK 17
- Android SDK 35
- Gradle 8.11.1

### 克隆项目

```bash
git clone https://github.com/MrWangCoke/NoteApp.git
cd NoteApp
```

### 使用 Android Studio 打开

1. 打开 Android Studio
2. 选择 `Open`
3. 选择项目根目录
4. 等待 Gradle Sync 完成
5. 连接模拟器或真机
6. 点击运行

### 命令行构建

Windows:

```bash
.\gradlew.bat assembleDebug
```

运行单元测试：

```bash
.\gradlew.bat testDebugUnitTest
```

## 我在这个项目中的收获

这个项目非常适合作为 Android 架构学习练手项目，能够帮助开发者理解：

- 如何从传统分层过渡到 Clean Architecture
- 如何在 Compose 项目中组织业务逻辑
- 如何使用 Room 持久化本地数据
- 如何使用 Hilt 解耦依赖创建逻辑
- 如何通过 UseCase 把业务逻辑从 UI 中抽离
- 如何使用 Flow 驱动响应式界面更新

## 后续可扩展方向

如果继续完善，这个项目还可以扩展出更多能力，例如：

- 搜索笔记
- 标签分类
- 富文本编辑
- 导出 / 导入笔记
- 云同步
- 用户登录与多端同步
- 深色 / 浅色主题切换
- 单元测试与 UI 测试补充
- 多模块拆分

## 已知说明

- 这是一个本地笔记应用，目前不包含云端同步
- 当前重点在于架构练习与 Compose 实践
- 项目最初参考教程版本较旧，当前仓库已经完成现代工具链适配

## 致谢

本项目参考了 Philipp Lackner 的 Clean Architecture Note App 教程实现思路，并结合当前 Android 工具链做了兼容升级和整理。

教程原始仓库：

- [philipplackner/CleanArchitectureNoteApp](https://github.com/philipplackner/CleanArchitectureNoteApp/tree/app)

## License

本项目仅用于学习与交流，如需商业使用，请根据你的实际代码贡献和引用内容自行补充合适的 License。
