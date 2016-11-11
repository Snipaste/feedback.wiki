I have concluded some frequent errors the users may encounter when using Snipaste.

## Windows

### "The program can't start because **api-ms-win-crt-runtime-l1-1-0.dll** is missing"
* Please install the correct version (32-bit/64-bit) of [Visual C++ Redistributable for VS 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
* If for some reason you cannot successfully install VC2015, you can also download this zip file ([32-bit](https://dl.snipaste.com/vc2015-dll-x86) | [64-bit](https://dl.snipaste.com/vc2015-dll-x64)). Unzip it and put all the dll files into the Snipaste directory

### "Not a valid 32-bit application" when running on Windows XP 32-bit
* Please [download](https://www.snipaste.com/download.html) the pack for XP

### "Network Error: 99" when checking for updates
* It's usually due to lack of libeay32.dll and ssleay32.dll in the Snipaste directory. Please first download the full pack and unzip it completely. Then you will be able to enjoy the online updater. :)

### The toolbar for image editing is all white or shows strange characters
* Please turn on the system's firewall
* Snipaste uses a ttf font to store the icons. If the system's firewall is turned off, the os does not allow any ttf fonts to be opened, which makes the icons on the toolbar cannot be loaded. Note that **Snipaste does not install any font into your system**. It just needs to open its internal ttf font. As to why ttf fonts are related to the system's firewall, well, I don't know either...
* This problem will be fixed in the future

### After restarting Snipaste, the settings return to the defaults
* Reason: Snipaste cannont write into config.ini under the same folder as Snipaste.exe
* The solution is thus straghtforward: make config.ini writable
  * Do not put Snipaste into the C:\Program Files\ or C:\Program Files(x86\. Files in such directories need admin privilege for write permission.
  * Maybe there are some problem with your disk permissions (possibly caused by system upgrade). Please google it yourself because the situation depends.
  * If the problem still exists, running Snipaste as an Admin should do the trick.
   * However, Snipaste will fail to start on system boot if you make it run as Admin while UAC is enabled and. You will need other methods to make it start on boot (like Task Scheduler).

### ~~Cannot set the hotkey for snipping to <kbd>PrintScreen</kbd>~~
* For the moment Snipaste does not support to capture <kbd>PrintScreen</kbd>. If you insist to use that key, please use third programs like [AutoHotkey](https://autohotkey.com/) to assist.
* Supported since v1.8.5

### Cannot set the hotkey to some combined keys (e.g. keys with <kbd>Win</kbd>)
* Combined keys with <kbd>Win</kbd> are occupied by the system
* Similarly, keys occupied by other programs cannot be used by Snipaste. Please unset the hotkeys in other programs.

### Sometimes the global hotkeys have no response
* If Snipaste is not run as admin, while the current active window is run as admin, the hotkeys will be ineffective
* Solutions
  * Click on the taskbar or any other non-admin window BEFORE you press the hotkey
  * Or, run Snipaste as admin too

### "Run on system startup" fails
* Have you checked "Run this program as an administrator" in the Properties Dialog of Snipaste.exe?
  * IF UAC is enabled, such programs will not be able to run on system startup by the shortcuts in the startup directory
  * Solutions
    * Uncheck "Run this program as an administrator"
    * Or, use Task Scheduler to make Snipaste start on boot

### UI elements in the Chrome browser cannot be automatically detected when snipping
* Please enable the `Global accessibility mode` in [chrome://accessibility/](chrome://accessibility/)
  * You need to enable this flag every time you launch Chrome
  * If you wish to enable `Global accessibility mode` automatically, you can launch Chrome with the `--force-renderer-accessibility` flag
* Firefox and IE naturally support this feature and need no further settings

### Code is syntax highlighted in the code editor, but after copied and pasted by Snipaste, the code in the image window is not syntax highlighted
* It is because the code you copied is pure text and not in HTML format
* If you want the text be syntax highlighted, please use code editors that support HTML copy
 * I would recommend using Visual Studio. With "Productivity Power Tools" extension installed and the extension's "HTML Copy" feature enabled, the pasted image will be rendered the same as the editor.
