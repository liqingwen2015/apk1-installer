# APK.1 安装器

Android 应用，用于识别并安装 `.apk` 和 `.apk.1` 文件。

微信等应用在传输 APK 时，可能会把文件名改成 `xxx.apk.1`。本项目的目标是让这类文件也能被直接识别、预览并交给系统安装器安装。

## 项目信息

- 应用名称：`APK.1 安装器`
- 正式版包名：`com.fangu.apk1installer`
- Beta 包名：`com.fangu.apk1installer.beta`
- Debug 包名：`com.fangu.apk1installer.dev`
- 最低支持：Android 8.0 (`minSdk 26`)
- 目标版本：Android 14 (`targetSdk 34`)
- 版本号：`1.0.0`
- 技术栈：Kotlin + Jetpack Compose

## 当前功能

- 支持接收外部 `ACTION_VIEW` / `ACTION_SEND` 的单文件安装包
- 支持识别 `.apk` 与 `.apk.1`
- 支持应用内扫描设备中可访问的安装包文件
- 支持手动选择文件
- 安装前展示基础信息：
  - 原始文件名
  - 文件大小
  - 包名
  - 版本号
- 安装前自动检查“允许安装未知应用”
- 通过 `FileProvider` 将缓存中的临时 APK 交给系统安装器
- 底部导航包含：
  - 首页
  - 关于

## 关于页内容

- 软件名称：`APK.1 安装器`
- 开发：`反骨科技 x 反骨仔 联合打造`
- 微信：`liqingwen1992`
- 支持复制微信号

## 构建环境

- JDK 21
- Gradle 8.7
- Android Gradle Plugin 8.5.2
- Kotlin 2.0.21
- compileSdk 34

## 本地构建

### 调试包

```powershell
.\gradlew.bat assembleDebug
```

输出路径：

```text
app/build/outputs/apk/debug/app-debug.apk
```

说明：

- `applicationId` 为 `com.fangu.apk1installer.dev`
- 应用名显示为 `APK.1 安装器 Dev`

### Beta 包

```powershell
.\gradlew.bat assembleBeta
```

输出路径：

```text
app/build/outputs/apk/beta/app-beta.apk
```

说明：

- `applicationId` 为 `com.fangu.apk1installer.beta`
- 默认使用 release 签名配置
- 应用名显示为 `APK.1 安装器 Beta`

### Release 包

```powershell
.\gradlew.bat assembleRelease
```

输出路径：

```text
app/build/outputs/apk/release/app-release.apk
```

说明：

- 当前项目已接入本地 release 签名配置
- 签名参数存放在根目录 `keystore.properties`
- keystore 文件默认位于 `keystore/release.jks`
- 这些文件已加入 `.gitignore`，避免误提交
- `applicationId` 固定为 `com.fangu.apk1installer`
- 应用名显示为 `APK.1 安装器`

## 测试

```powershell
.\gradlew.bat testDebugUnitTest
```

## 关键目录

- `app/src/main/java/com/mycodeup/apk1installer`
  - 现有源码文件仍位于这个目录下
  - Kotlin `package` 已切换为 `com.fangu.apk1installer`
- `app/src/main/res`
  - Android 资源文件
- `app/build/outputs/apk`
  - 构建产物输出目录

## 注意事项

- Android 11 及以上，首次扫描设备文件时可能需要授权“所有文件访问”
- 首次安装时，如果系统未允许本应用安装未知应用，会先跳到系统设置页
- 扫描结果优先通过 `MediaStore` 获取，找不到时再走文件系统兜底
- 正式版、Beta、Debug 现在使用不同包名，可以同时安装，避免后续覆盖冲突
