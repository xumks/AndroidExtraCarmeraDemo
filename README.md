# AndroidDemo

AndroidDemo 是一个基于 Android Java、JNI 和厂商相机 SDK 的工业相机演示项目。应用会通过 USB 枚举相机设备，打开相机后在 `SurfaceView` 中实时预览，并提供曝光、模拟增益、分辨率、触发、白平衡、拍照和参数保存等基础控制能力。

## 截图

![应用界面截图](./ScreenShot_2026-06-28_224438_788.png)

## 主要功能

- USB 相机枚举与权限申请，支持无 Root 的 USB 访问流程。
- 相机初始化、关闭和生命周期管理。
- 实时画面采集并渲染到 `SurfaceView`。
- 曝光时间和模拟增益滑动调节。
- 预设分辨率选择和自定义图像尺寸设置。
- 连续采集、软触发和硬触发模式选择。
- 一次白平衡、单帧抓拍和相机参数保存。
- 采集帧率、显示帧率和丢帧统计显示。

## 技术栈

- 语言：Java、C++
- UI：Android XML Layout、`SurfaceView`
- 构建：Gradle、Android Gradle Plugin 3.5.2
- 原生构建：CMake 3.4.1+
- SDK：`compileSdkVersion 28`、`minSdkVersion 15`、`targetSdkVersion 22`
- 依赖：Android Support AppCompat 28.0.0-rc02、JUnit、Espresso
- Native SDK：`libmvsdk.so`

## 项目结构

```text
AndroidDemo/
├── app/
│   ├── CMakeLists.txt
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── cpp/mvCamera.cpp
│       ├── include/
│       ├── java/com/chinavision/yjf/androiddemo/
│       │   ├── MainActivity.java
│       │   ├── mvCamera.java
│       │   ├── mvCameraCallback.java
│       │   └── LogToFile.java
│       ├── jniLibs/
│       │   ├── arm64-v8a/libmvsdk.so
│       │   ├── armeabi/libmvsdk.so
│       │   ├── armeabi-v7a/libmvsdk.so
│       │   ├── x86/libmvsdk.so
│       │   └── x86_64/libmvsdk.so
│       └── res/layout/activity_main.xml
├── gradle/wrapper/
├── build.gradle
├── settings.gradle
└── ScreenShot_2026-06-28_224438_788.png
```

## 运行环境

- Android Studio 3.5 或兼容版本
- JDK 8
- Android SDK Platform 28
- Android NDK 与 CMake
- 支持的 USB 相机设备
- ndk 22.1.7171670

当前 `app/build.gradle` 中默认仅启用 `armeabi-v7a`：

```gradle
ndk {
    abiFilters "armeabi-v7a"
}
```

如需构建其他 ABI，请根据目标设备修改 `abiFilters`，并确认 `app/src/main/jniLibs/<ABI>/libmvsdk.so` 存在。

## 构建与安装

使用 Android Studio：

1. 使用 Android Studio 打开项目根目录。
2. 等待 Gradle Sync 完成。
3. 连接 Android 设备并授予 USB 权限。
4. 选择 `app` 运行配置，点击 Run。

使用命令行构建 Debug 包：

```powershell
.\gradlew.bat assembleDebug
```

生成的 APK 通常位于：

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 核心实现

- `MainActivity.java`：负责界面初始化、相机打开/关闭、采集线程、帧率统计和按钮事件处理。
- `mvCamera.java`：封装 USB 权限申请、设备枚举和 Native 相机接口声明。
- `mvCamera.cpp`：JNI 层实现，连接 Java 与厂商 Native SDK。
- `CMakeLists.txt`：构建 `mvCamera` 动态库，并链接预编译的 `libmvsdk.so`。
- `activity_main.xml`：定义曝光、增益、分辨率、触发、白平衡、拍照、参数保存和预览区域。

## 权限说明

项目在 `AndroidManifest.xml` 中声明了以下权限：

- `android.permission.INTERNET`
- `android.permission.READ_EXTERNAL_STORAGE`
- `android.permission.WRITE_EXTERNAL_STORAGE`
- `android.permission.MOUNT_UNMOUNT_FILESYSTEMS`

应用启动并发现 USB 相机后，会请求 USB 设备访问权限。抓拍图片默认保存到 `/mnt/sdcard/`，文件名格式为 `cam_snap001.png`、`cam_snap002.png` 等。

## 注意事项

- 这是一个相机 SDK 演示项目，运行效果依赖实际硬件、USB 权限和 `libmvsdk.so`。
- 根目录的 `local.properties` 通常包含本机 SDK 路径，不建议提交到公开仓库。
- `jcenter()` 已停止维护，如需升级 Gradle 或依赖版本，建议迁移到 `google()` 和 `mavenCentral()`。
- 新版本 Android 对存储权限和前台 USB 交互有更严格限制，适配高版本系统时可能需要调整权限和文件保存方式。

## 许可证

当前项目未包含明确许可证文件。如需开源或商用，请先确认厂商相机 SDK、预编译动态库和项目源码的授权范围。
