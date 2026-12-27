# dsh-boot-intro · DSH 开机动画

这是 DeepSeek Harness（DSH）的开机动画插件。仓库地址：

https://github.com/3080815115-sys/wyyy

安装本插件后，开机动画会自动装上。用户不需要再上传开机视频。

本插件**不会**自动铺聊天界面壁纸。插件自己的壁纸层默认关闭，因此不会和用户在 DSH 里另外设置的壁纸重叠。聊天壁纸原视频放在本仓库的 `聊天壁纸原视频/` 文件夹里，需要用户自己下载，再到 DSH 的壁纸设置里添加。

本插件基于第三方插件 [@ultraslow/dsh-boot-skin](https://github.com/Hankerlove/oh-my-dsh-plugin/tree/main/packages/dsh-boot-skin) 0.1.0（MIT）修改。出处与许可见仓库中的 [NOTICE](./NOTICE) 和 [LICENSE](./LICENSE)。插件名、路由和数据目录都改成了 boot-intro，数据目录为 `$DSH_HOME/boot-intro/`（默认 `~/.dsh/boot-intro/`），与原插件的 `~/.dsh/boot-skin/` 互不影响。

## 一、在 DSH 里安装插件

1. 打开 DSH，进入「插件」，点「添加插件」。
2. 在「包名或地址」里填入这个 GitHub 仓库地址：

   ```
   https://github.com/3080815115-sys/wyyy
   ```

3. 确认安装，并按提示重启 DSH。
4. 重启后开机动画会自动播放。插件第一次加载时，会把自带的 `assets/dsh_boot_intro_7s.mp4` 写到 `~/.dsh/boot-intro/`，并设为开机动画。用户不用上传开机视频。

也可以在终端安装（`<profile>` 换成实际使用的 profile，例如 `desktop` 或 `web`）：

```sh
dsh plugin --profile <profile> add github:3080815115-sys/wyyy
```

装完同样要重启 DSH。

注意：已经装了 `@ultraslow/dsh-boot-skin`，并且正在用它放开机动画的人，不要再装这个插件，否则两段开机动画可能都会播放。

## 二、自己添加聊天界面壁纸

插件不会自动铺聊天壁纸。它自带的壁纸层默认关闭，所以不会和你自己加的壁纸重叠。

1. 从本仓库的 [`聊天壁纸原视频/`](./聊天壁纸原视频/) 下载视频：
   - 推荐：[`dsh_chat_wallpaper_p2_120fps.mp4`](./聊天壁纸原视频/dsh_chat_wallpaper_p2_120fps.mp4)（120 帧）
   - 备选：[`dsh_chat_wallpaper_p2_60fps.mp4`](./聊天壁纸原视频/dsh_chat_wallpaper_p2_60fps.mp4)（60 帧，文件更小）
2. 打开 DSH 的设置，找到壁纸插件 `dsh-wallpaper-bg` 的设置（需要已经安装 `dsh-wallpaper-bg`）。
3. 选择自定义上传，选中上面下载的视频，保存后即可看到聊天界面壁纸。

## 三、许可

本插件以 MIT 许可发布。原始插件 `@ultraslow/dsh-boot-skin` 的版权与 MIT 许可保留在 [LICENSE](./LICENSE) 中，修改说明见 [NOTICE](./NOTICE)。
