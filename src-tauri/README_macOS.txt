ComfyPanel Turbo Bar - macOS Installation Guide / macOS 安装说明
==================================================================

[English]
1. Drag "ComfyPanel Turbo Bar.app" into the Applications folder.
2. On first launch, if macOS says "ComfyPanel Turbo Bar.app is damaged and can't be opened"
   or "cannot be verified", open Terminal and run:

   xattr -d com.apple.quarantine "/Applications/ComfyPanel Turbo Bar.app"

3. After running the command, you can open ComfyPanel Turbo Bar normally.

------------------------------------------------------------------

[中文]
1. 请先将 ComfyPanel Turbo Bar.app 拖入右侧 Applications（应用程序）文件夹中。
2. 首次打开时，如果系统提示“已损坏，无法打开”或“无法验证开发者”，
   请打开 macOS 自带的“终端（Terminal）”应用，复制并粘贴以下命令后按回车：

   xattr -d com.apple.quarantine "/Applications/ComfyPanel Turbo Bar.app"

3. 执行完成后，即可正常打开 ComfyPanel Turbo Bar。
