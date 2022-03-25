* [Read this page in English (英语)](https://github.com/Soreepeong/XivAlexander/wiki/XivAlexander-Help)
* [한국어로 보기 (Read this page in Korean)](https://github.com/Soreepeong/XivAlexander/wiki/XivAlexander-도움말)

## 基本信息
* 请参考 **[Installation and Load Once](https://github.com/Soreepeong/XivAlexander/wiki/Installation-and-Load-Once)** 中的说明进行安装和删除。
* 关于主窗口（控制窗口）中可以访问的菜单项目，请参考 **[Interface: Main Menu](https://github.com/Soreepeong/XivAlexander/wiki/Interface:-Main-Menu)**。
  * 如果你关闭了控制窗口，请在任务栏中寻找一个齿轮图标。
* **关闭了主窗口** 并且不知道在哪里打开？找到你的任务栏，双击或者右键齿轮图标。

## 高延迟双插助手
在1.14.8.46版本之前被称为"High Latency Mitigation".

* 如果游戏刚刚更新过，并且高延迟双插助手无法生效，请参考 **[find opcodes](https://github.com/Soreepeong/XivAlexander/wiki/How-to-find-opcodes)**.
  * 当游戏刚刚更新之后，ACT不能使用的时候，这个功能也无法使用，但是你可以自己替换opcodes，之后一般就能够正常使用了。
  * 打开控制窗口，选择 `Configure` > `Edit Opcode Configuration` 来应用新的opcodes.
* 尝试[Framerate Locking](https://github.com/Soreepeong/XivAlexander/wiki/Interface:-Framerate-Locking)来获取更“实事求是”的gcd.
  * 注：实际gcd间隔会受到帧率的影响。

## 打Mods
* 如果你需要通过XivAlex来打Mods，请参考 **[Modding](https://github.com/Soreepeong/XivAlexander/wiki/Modding)**.
* 关于如何更改游戏中的文本显示语言和方式，请参考 **[EXDF Transformation Rules](https://github.com/Soreepeong/XivAlexander/wiki/EXDF-Transformation-Rules)**.
* 关于如何自定义游戏中的字体，请参考 **[Set up font replacement](https://github.com/Soreepeong/XivAlexander/wiki/Set-up-font-replacement)**.
* 关于如何在游戏中聆听更高质量的音乐（音频），请参考 **[Upgrade Music Quality](https://github.com/Soreepeong/XivAlexander/wiki/Upgrade-Music-Quality)**.

## 其他信息
* **因为本程序使用了DLL注入，你的杀毒软件可能会报毒。**
  你可能需要把 `XivAlexander32/64.dll` 和 `XivAlexanderLoader32/64.exe` 添加到白名单中。
  具体如何操作，请参考你所使用的杀毒软件的说明手册。
* 如果你使用 **[FFXIVQuickLauncher](https://github.com/goatcorp/FFXIVQuickLauncher)** 并且不想“安装” XivAlexander，但是仍然想要它 **跟随游戏自动启动**, 打开XIVLauncher设置，找到`Auto-Launch`选项，点击`Add new`按钮，找到`XivAlexanderLoader64.exe`，并在命令行参数(command line parameters)中设置`-a load`. 在接下来的页面中你不需要勾选3个选项框中的任何一个——直接点击OK就可以了。