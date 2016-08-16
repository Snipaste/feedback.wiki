I have concluded some frequent errors the users may encounter when using Snipaste.

## Windows

### "The program can't start because **api-ms-win-crt-runtime-l1-1-0.dll** is missing"
* Please install the correct version (32-bit/64-bit) of [Microsoft Visual C++ Redistributable for VS 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)

### "The program can't start because **Qt5Core.dll** is missing"
* If you are the first to use Snipaste, please download the full pack instead of the upaste pack

### "Not a valid 32-bit application" when running on Windows XP 32-bit
* Please [download](http://www.snipaste.com/download.html) the full pack or update pack for XP

### The toolbar for image editing is all white or shows strange characters
* Please turn on the system's firewall
* Snipaste uses a ttf font to store the icons. If the system's firewall is turned off, the os does not allow any ttf fonts to be opened, which makes the icons on the toolbar cannot be loaded. Note that **Snipaste doest not install any font into your system**. It just needs to open its internal ttf font. As to why ttf fonts are related to the system's firewall, well, I don't know either...

### After restarting Snipaste, the configs return to the defaults
* Please check with your disk permissions
* Snipaste needs to read and write the config.ini file in the folder containing snipaste.exe. Note that I am NOT asking you to run Snipaste as an Admin. **Snipaste does not need the Admin priviledges**. But if there are problems with your disk permissions (which is usually due to sytem upgrade), Snipaste may not be able to write into the config.ini file. That's why the configs are always the defaults. As to how to resolve the disk permision problem, please goolge it yourself because the situation depends. If you still can't figure it out, run Snipaste as an Admin should do the trick. Please be assured that, if Snipaste is downloaded from the [official site](http://snipaste.com/download.html), Snipaste will not do unnecessary things even if it has admin priviledges.

### 截图时候，鼠标一点击就自动退出了截图 
* ~~请关闭词典软件的取词、划译等类似功能~~
* v1.7 已经修复此问题，可以和取词、划译等功能共存了

### 无法设置截图快捷键为 `PrintScreen`
* 暂时不支持捕捉 `PrintScreen` 按键，如果坚持使用它，请使用第三方软件（如 [AutoHotkey](https://autohotkey.com/)）进行辅助

### 无法设置快捷键为某些快捷键（如带 `Win` 的组合键）
* 带 `Win` 的组合键被系统占用了
* 同理，已经被其他程序占用的的快捷键，也是不能为 Snipaste 所用的，请先在其他软件解除掉

### 截图时无法自动选取 Chrome 浏览器窗口的页面元素
* 请在 [chrome://accessibility/](chrome://accessibility/) 打开 `Global accessibility mode`
* Firefox 及 IE 浏览器则无需额外设置

### 截图时自动识别的窗口大了一圈
* v1.6 之前，识别 Windows 标准样式的窗口时确实没注意处理，v1.6 已经改进
* 如果不是 Windows 标准样式的窗口，识别范围就不会准确，需要对不同程序的窗口进行适配
  * 根据大家的要求，v1.6 适配了 QQ 的相关窗口

### 代码编辑器里带语法高亮的代码，复制后贴出来并没有语法高亮
* 这是因为你复制出来的代码并没有带 HTML 格式
* 若需要此功能，请使用带 HTML 格式复制的代码编辑器
 * 推荐使用 Visual Studio，并安装 Productivity Power Tools 插件，打开插件的 "HTML Copy" 功能，这样贴出来的图片可以和编辑器渲染的一样
