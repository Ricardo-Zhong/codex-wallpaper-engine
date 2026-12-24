# Codex Wallpaper Engine · Windows 版

给 Windows 上的 Codex 桌面端添加动态壁纸。可以使用本地图片、视频和 Steam 创意工坊场景，也可以通过龙动画入口查看任务状态、打开壁纸设置。

**[下载 0.13.0 Windows 安装包（ZIP）](https://raw.githubusercontent.com/Ricardo-Zhong/codex-wallpaper-engine/7b34391f595ad54a606c2acbb6fc43f5c5940c34/Codex-Wallpaper-Engine-0.13.0-Windows.zip)**

## 首次安装

1. 安装 **Microsoft Store 版 Codex 桌面端**和 **Node.js 22.12.0 或更高版本**。打开 Windows PowerShell，运行 `node --version` 确认版本。
2. 下载上方 ZIP，右键选择 **全部解压**。进入能看到 `Install.ps1` 的文件夹，在此处打开 Windows PowerShell。
3. 先运行检查命令。看到 `Package and prerequisites OK` 后，再运行安装命令。

   ```powershell
   .\Install.ps1 -CheckOnly
   .\Install.ps1
   ```

4. 安装成功后，桌面会出现 **Codex Wallpaper** 快捷方式。保存当前工作，从系统托盘完全退出正在运行的 Codex，再双击这个快捷方式。

安装按当前 Windows 用户生效。遇到已有插件目录、个人数据目录或同名快捷方式时，安装脚本会停止，以保护原文件。升级前请备份设置和上传的素材。公司电脑需允许使用本地调试端口；遇到脚本策略限制，请联系管理员。

## 平时点哪个图标？

**要带壁纸启动，就点安装程序创建的「Codex Wallpaper」。** 习惯从任务栏启动的话，右键这个桌面快捷方式，选择 **固定到任务栏**。两个图标可能很像，可在快捷方式属性中核对目标路径：

```text
%USERPROFILE%\.codex-wallpaper-engine\DirectLaunch\Codex.exe
```

这个入口会启动官方桌面程序并连接壁纸宿主。直接点击开始菜单里的官方 ChatGPT / Codex 入口冷启动，可能缺少壁纸所需的调试端口。此时请保存工作，从托盘退出，再点 **Codex Wallpaper**。插件安装程序不会添加开机启动项。

## 龙动画怎么用？

- **打开设置**：单击窗口里的龙图标，或按 **Ctrl + Alt + W**。如果以前移动过图标，它可能出现在窗口其他位置。
- **移动入口**：按住龙图标拖到合适的位置，松开后会记住位置。
- **查看任务状态**：龙会根据当前聊天界面识别到的状态，在待机、忙碌、等待批准、完成和出错动画之间切换。审批仍在聊天里的审批按钮上操作。

## 使用 Steam 创意工坊壁纸

1. 在 Steam 中打开 **Wallpaper Engine** 的创意工坊，订阅喜欢的壁纸，等待 Steam 下载完成。插件读取本机 Steam 库中的作品，安装包不附带工坊素材。
2. 用 **Codex Wallpaper** 启动桌面端，单击龙图标或按 **Ctrl + Alt + W**，打开 **壁纸** 页。
3. 找到作品缩略图，**直接点击缩略图**即可应用。面板顶部的「当前」会显示作品名称。「场景」由内置渲染器加载，可以先看到预览图，再看到动态画面。「网页 · 不支持播放」类型在本版本中无法选用。
4. 想自动切换时，先把多张壁纸分别**加入轮播**，再点**启用轮播**。只想用自己的素材时，把图片或视频拖到壁纸页底部的上传区域即可。

**找不到刚订阅的作品？** 先确认 Steam 下载已完成，并检查对应 Steam 库的 `steamapps\workshop\content\431960` 下是否有该作品目录和 `project.json`，稍后重新打开壁纸面板。

## 检查运行状态

在 PowerShell 中运行：

```powershell
node "$env:USERPROFILE\.codex\plugins\codex-wallpaper-engine\bin\cwe.mjs" status
```

看到「守护：在跑」和「页面注入 已挂上」表示宿主已连接当前窗口。安装包内附 `LICENSE`、`NOTICE` 和第三方组件许可。
