I have concluded some frequent errors the users may encounter when using Snipaste.

## Windows

### "The program can't start because **api-ms-win-crt-runtime-l1-1-0.dll** is missing"
* Please install the correct version (32-bit/64-bit) of [Visual C++ Redistributable for VS 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)

### "The program can't start because **Qt5Core.dll** is missing"
* If you are the first to use Snipaste, please download the full pack instead of the update pack

### "Not a valid 32-bit application" when running on Windows XP 32-bit
* Please [download](http://www.snipaste.com/download.html) the full pack or update pack for XP

### The toolbar for image editing is all white or shows strange characters
* Please turn on the system's firewall
* Snipaste uses a ttf font to store the icons. If the system's firewall is turned off, the os does not allow any ttf fonts to be opened, which makes the icons on the toolbar cannot be loaded. Note that **Snipaste does not install any font into your system**. It just needs to open its internal ttf font. As to why ttf fonts are related to the system's firewall, well, I don't know either...

### After restarting Snipaste, the settings return to the defaults
* Please check with your disk permissions
* Snipaste needs to read and write the config.ini file in the folder containing snipaste.exe. Note that I am NOT asking you to run Snipaste as an Admin. **Snipaste does not need the Admin privileges**. But if there are problems with your disk permissions (which is usually due to system upgrade), Snipaste may not be able to write into the config.ini file. That's why the settings are always the defaults. As to how to resolve the disk permission problem, please google it yourself because the situation depends. If you still can't figure it out, running Snipaste as an Admin should do the trick. Please be assured that, if Snipaste is downloaded from the [official site](http://snipaste.com/download.html), Snipaste will not do unnecessary things even if it has admin privileges.

### Cannot set the hotkey for snipping to `PrintScreen`
* For the moment Snipaste does not support to capture `PrintScreen`. If you insist to use that key, please use third programs like [AutoHotkey](https://autohotkey.com/) to assist.

### Cannot set the hotkey to some combined keys (e.g. keys with `Win`)
* Combined keys with `Win` are occupied by the system
* Similarly, keys occupied by other programs cannot be used by Snipaste. Please unset the hotkeys in other programs.

### UI elements in the Chrome browser cannot be automatically detected when snipping
* Please enable the `Global accessibility mode` in [chrome://accessibility/](chrome://accessibility/)
  * You need to enable this flag every time you launch Chrome
  * If you wish to enable `Global accessibility mode` automatically, you can launch Chrome with the `--force-renderer-accessibility` flag
* Firefox and IE naturally support this feature and need no further settings

### When snipping, the detected window size is larger than the actual window
* If the window is not a Windows standard style window, the size will not be correct. In this case, Snipaste would need to make special adaptions for the windows of different programs.
  * According to users' request, v1.6 has made adaptions for QQ's windows

### Code is syntax highlighted in the code editor, but after copied and pasted by Snipaste, the code in the image window is not syntax highlighted
* It is because the code you copied is pure text and not in HTML format
* If you want the text be syntax highlighted, please use code editors that support HTML copy
 * I would recommend using Visual Studio. With "Productivity Power Tools" extension installed and the extension's "HTML Copy" feature enabled, the pasted image will be rendered the same as the editor.
