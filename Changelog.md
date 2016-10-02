# v1.8.3
### Fixed:

* Wrong snip history folder is used (a bug of v1.8.2)
* Snipaste mistakenly exits due to double click on the tray icon

### Improved:

* The theme color will now be applied to the shadow of the active image window

# v1.8.2
### New:

* [[Advanced-Configs]]：General/history_dir 

### Fixed:

* Snipaste fails to restart after auto update, for some users
* After closing a group from the tray menu, the menu does not hide itself

### Improved:

* Remove "Restart" from enhanced tray mene
* Check and remove unused group folders in the history directory on startup

# v1.8.1
### Fixed:

* Some user-modified settings are not correctly applied after restar
* (XP) Fail to create startup link for non-English system

### Improved:

* Show notification if config.ini is not writable

# v1.8
### New:

* Thumbnail mode for the image windows (double click on it)
* (Option) Thumbnail size
* "Restore Defaults" buttons in Preferences Dialog
* The alpha channel can be applied to marker pen now

### Fixed:

* Window detection for maximized windows and fullscreen windows
* Again, window detection problems on HiDPI screens
* Dual screen (when primary screen is at bottom and screen borders are not aligned) problems of snipping
* Shape controllers are unexpectedly drawn when saving to an image
* Rectangle/Ellipse/LineStrip/Pencil drawing when using semi-transparent colors

### Improved:

* The alpha value is now saved for small colors buttons too

# v1.7.3

### Fixed:
* Taskbar area is not included if the detected window is fullscreen
* (XP) kernel32.dll error
* (XP) Unable to set global hotkeys

### Improved:
* Remember the arrow size for next edit
* Restore the arrow sizes and text sizes after Snipaste is restarted
* Make Quick Save folder path editable
* Ignore transparent window from window detection
* (XP) Remove window animation for the first snipping after started

# v1.7.2

### Fixed:
* Task bar icon for the snipping windows is noticable
* Snipping area is set automatically on entering snipping (under some conditions)
* Cursor shape is not updated as it should when snipping
* Image window attaching is not working (by holding Shift key, then move the image window to align to another window and then release the mouse button)

# v1.7.1

### Fixed:
* Some message boxes are obscured by the option dialog
* Lack of msvcr120.dll for some Win 7 x64 users

### Improved:
* Remove the delay for directly pasting the screenshot to the screen

# v1.7

### Fixed:

* The conflict with some translation programs (Tested on Bing Dictionary, Youdao Dictionary and QTranslate) [#64](https://github.com/liulex/Snipaste-Feedback/issues/64)
* Snipaste becomes unresponsive when detecting some UI elements [#95](https://github.com/liulex/Snipaste-Feedback/issues/95) [#116](https://github.com/liulex/Snipaste-Feedback/issues/116)
* UI element detection is not working for some users [#61](https://github.com/liulex/Snipaste-Feedback/issues/61)
* Failed to obtain keyboard focus on entering snipping, under certain conditions [#114](https://github.com/liulex/Snipaste-Feedback/issues/114)
* Possible crashes when pasting the screenshot to the screen directly [#119](https://github.com/liulex/Snipaste-Feedback/issues/119)
* Slowing down the machine when trying to paste a huge file as an image window [#102](https://github.com/liulex/Snipaste-Feedback/issues/102)
* Unable to snip with fingers on a touch screen
* `Ctrl`+`Shift`+`S` sometimes has no effect [#42](https://github.com/liulex/Snipaste-Feedback/issues/42)
* Press `Shift` when drawing an rectangle or ellipse, the icons on the paint bar are not consistent [#53](https://github.com/liulex/Snipaste-Feedback/issues/53)
* Blurry image on some HiDPI screens with some settings [#74](https://github.com/liulex/Snipaste-Feedback/issues/74)
* Incorrect scaling on image windows for some HiDPI screens with some settings [#74](https://github.com/liulex/Snipaste-Feedback/issues/74)
* Incorrect rendering for semi-transparent text
* Incorrect rendering for eraser and mosaic on semi-transparent background
* Duplicated image windows under certain conditions
* The image window is not activated (with the corresponding option checked) when it is pasted directly from snipping
* The borders are incorrectly taken into the screenshot for some users

### Improved:

* No more rotation when dragging the text box, unless you hold `Ctrl`
* The last postfix is remembered and applied when you save an image from a file save dialog
* Fix the arrow size instead of adjusting according to its length, but the user can change its size by `Mouse scrolling` or pressing `1` `2`
* Merge the Quick Save Folder for Snip and Paste
* Now you can click on the group name in the tray menu to switch to that group. To rename or close a group, right click on the group name.
* Add a rainbow corner on the bigger color button to indicate it can be used to pick a color (By Fubuki)
* "Hide" a single image is now called "Close", in order to distinguish with "Hide all images"
* In case you get stuck in snipping, now you can click on the tray icon to force exit Snipaste when you are snipping
* When you text box is empty, double click on it will also trigger a screenshot
* The magnifier will auto adjust its size according to the screen DPI

### New:

* Auto updater
* Press `Tab` to toggle between picking a window/ picking an UI element when snipping
* Press `3` `4` to flip the image on an image window
* (Option) General: Enhanced tray menu
* (Option) Snip: Capture the cursor (You can also press ` to toggle when you are snipping)
* (Option) Snip: Pin to screen by clicking the mid-button [#63](https://github.com/liulex/Snipaste-Feedback/issues/63)
* (Option) Snip & Paste: Copy as Windows Bitmap [#20](https://github.com/liulex/Snipaste-Feedback/issues/20)
  * If you cannot paste the image into some apps (like Skype and UWP Wechat), check it. But in the meantime the alpha channel is lost
* (Option) Snip: Border width
* (Option) Snip: Show mask in the magnifier
* (Option) Snip: Show border in the magnifier
* (Option) Snip: Auto show cross lines
* (Option) Snip: Quit snipping if any other window is activated
* (Option) Paste: Default opacity [#96](https://github.com/liulex/Snipaste-Feedback/issues/96)
* (Option) Paste: Mnemonics on the context menu
* (Option) Paste: Flash after switching to another group
