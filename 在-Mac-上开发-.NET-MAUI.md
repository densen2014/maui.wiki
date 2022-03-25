.NET 多平台应用程序 UI (.NET MAUI) 是一个跨平台框架，用于使用 C# 和 XAML 创建本机移动和桌面应用程序，这些应用程序可以从单个共享代码库在 Android、iOS、macOS 和 Windows 上运行。

###先决条件
* Xcode 13 [最新版本](https://xcodereleases.com/) - 可从 Mac App Store 或 <https://developer.apple.com> 下载
* [Android Studio](https://developer.android.com/studio)
  * 最新的 Android SDK（API 31 或更高版本）
  * Android 模拟器（可选）- 安装后，创建并启动 Android 模拟器。或者，您可以使用为开发配置的 Android 设备。
* [OpenJDK 11](https://docs.microsoft.com/en-us/java/openjdk/download#openjdk-11)
* [VS Code](https://code.visualstudio.com/)（推荐）
  * [Omnisharp 扩展](https://marketplace.visualstudio.com/items?itemName=ms-dotnettools.csharp)

###使用 .NET MAUI 安装 .NET 6
 1. 从dotnet/installer下载并运行最新的 .NET 6 安装程序。
打开终端并检查您是否已准备好安装 .NET MAUI。
`dotnet --version`
2. 使用workload工作负载安装命令安装 .NET MAUI：
`sudo dotnet workload install maui --source https://api.nuget.org/v3/index.json`

###创建APP应用
 创建一个新的应用程序并运行：
```
dotnet new maui -n "MyMauiApp"
MyMauiApp
dotnet build -t:Run -f net6.0-maccatalyst
```
![](https://img2022.cnblogs.com/blog/1980213/202203/1980213-20220326065228044-239806979.png)

这将恢复项目依赖项、编译应用程序并启动。-f 参数是“目标框架”。选项包括：

* net6.0-android
* net6.0-ios
* net6.0-maccatalyst
* net6.0-windows （mac下不可运行）

要在 Windows 上运行 Windows（UWP）框架，需要安装 Visual Studio 2022 preview。

###以 iOS 为目标
为了以 iOS 模拟器（iOS emulator）为目标，您需要提供设备 ID (UUID)。打开 Xcode，然后转到 Windows > 设备和模拟器 （Windows > Devices and Simulators）。右键单击要使用的模拟器并复制“设备标识符（Device Identifier）”。

![](https://img2022.cnblogs.com/blog/1980213/202203/1980213-20220326065605110-168550147.png)

现在将值附加到参数-p:_DeviceName=:v2:uuid=：

`dotnet build -t:Run -f net6.0-ios -p:_DeviceName=:v2:udid=02C556DA-64B8-440B-8F06-F8C56BB7CC22`

以安卓为目标
在构建 Android 应用程序之前，请启动模拟器或使用adb connect. 然后命令运行：

`dotnet build -t:Run -f net6.0-android`

![](https://img2022.cnblogs.com/blog/1980213/202203/1980213-20220326065737267-1444097777.png)

> 故障排除提示：如果您收到错误提示您需要在 Visual Studio 中设置 JavaSdkDirectory，您可能需要将以下内容添加到项目目录中的文件“Directory.Build.props”中。

```
<Project>
    <PropertyGroup>
        <JavaSdkDirectory Condition="'$(JavaSdkDirectory)'=='' and '$(JAVA_HOME_8_X64)'!=''">$(JAVA_HOME_8_X64)</JavaSdkDirectory>
    </PropertyGroup>
</Project>
```


----
参考资料 <https://github.com/dotnet/maui/wiki/macOS-Install>