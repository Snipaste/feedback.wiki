Snipaste - A new way to boost your productivity

Snipaste consists of three major functionalities: `Snip`, `Image edit` and **`Paste`**.

## Snip

#### How to start snipping
* By hotkey (default `F1`)
* Left click on the tray icon

#### What is a `successful snipping`
* Save to clipboard ( ![](http://ww3.sinaimg.cn/large/006fVPCvjw1f6vjmpa2lfj300g00g0e2.jpg) / `Ctrl`+`C` / double-click on the snipping area)
* Save to file ( ![](http://ww4.sinaimg.cn/large/006fVPCvjw1f6vjh5pxeej300g00g0e0.jpg) / `Ctrl`+`S`)
* Paste to screen ( ![](http://ww1.sinaimg.cn/large/006fVPCvjw1f6vjm0tf3jj300g00g0e7.jpg) / `Ctrl`+`W`)

#### When will the snipping abort
* Press `Esc` at any moment
* Click the `X` button at any moment
* Right click when you are not editing, now you can re-edit the snipping area. Right click again to quit snipping without saving
* Any window of other programs is activated at any moment

#### Replay your snipping history
* Press `,` or `.` after you start snipping
* Only `successful snippings` will appear in the snipping history
* The max number of history records can be set in the option dialog

#### Move the cursor by 1 pixel
 * `W` `A` `S` `D`

#### Adjust the snipping area by a pixel
* Hold `Mouse left button`+`W` `A` `S` `D` (**Recommended!** You can move, enlarge and shrink the area in this way.）
* Move the area： `↑` `←` `↓` `→`
* Enlarge the area：`Ctrl`+`↑` `←` `↓` `→`
* Shrink the area：`Shift`+`↑` `←` `↓` `→`

#### The magnifier
* The magnifier will automatically appear when it should
* If it is not visible when you need it, hold `Alt`

#### Pick and copy the color (in RGB/Hex)
* Press `C` when the magnifier is visible. You can then press `F3` to paste it as a color card, or press `Ctrl`+`V` to paste it into other programs

## Image Edit
#### How to finish editing the current shape manually
* `Mouse right-click`

#### How to re-edit a finished shape
* `Undo` **until the shape you want to edit disappears**，then `Redo`

#### I would like to use my own color instead of those in the color board
* Please press the bigger color button

#### How to adjust the text size
* Please drag the corners of the text box

#### How to adjust the text size but keep the text horizontal/vertical
* Hold `Shift` before you drag the corners of the text box

#### How to adjust the text size but keep the text rotation unchanged
 * Hold `Ctrl` before you drag the corners of the text box

## Paste
In most cases, "Paste" is to convert the content in the system clipboard into an image and make it a topmost window.

Therefore, whether an image will come out, or what will appear when you paste, depends on the content in your system clipboard.

#### How to paste
* By hotkey (default `F3`)
* `Mouse middle-click `on the tray icon
* Choose `Paste to screen` when you are snipping

#### When can I paste
* There is an image in the clipboard
* There is color information in the clipboard
 * RGB：three 0~255 integers or three 0~1 float numbers
 * HEX：a valid hex color value starting with #
* There is text in the clipboard
 * Pure text
 * HTML text
* There is a file path in the clipboard (i.e. you copied some file(s))
 * If the file is an image, the image will be pasted
   * If you paste again, the file path will be converted into an image and be pasted
 * If the file is not an image, the file path will be converted into an image and be pasted
 * Starting from v1.5, you can choose never paste file paths in the option dialog

#### Rotate the image window
* `1` `2`

#### Scale the image window
* `Mouse scroll`
* `+` `-`
* Drag the border of the window

#### Set the transparency of the image window
* `Ctrl`+`Mouse scroll`
* `Ctrl`+`+` `-`

#### Make all images unclickable
* By hotkey (default `F4`)
 * Please notice the change in the tray icon :-)

#### Hide an image window
* `Double-click` / `Ctrl`+`Left-click` / `Esc`
* The hidden image can be recovered by another pasting, unless the max hidden number is reached
* The max hidden number for pasting can be set in the option dialog (default/recommended to be **1**）

### Hide all image windows
* By hotkey (default `Shift`+`F3`)
* Press the hotkey again to show all image windows
* Hiding images in this way is **completely different** from the above Single-Image-Hiding, which means hiding all images will not affect the hidden image counting.

#### Destroy the image
* `Shift`+`Esc`
* Choose `Destroy` in the image window's context menu
* A destroyed image will not be recovered by another pasting
  * But it still comes out if I paste again!
    * It is because there is content in your clipboard. Snipaste just pastes it as a new image.

#### The magnifier
* Just like when you are snipping, hold `Alt` to show the magnifier

#### Pick and copy the color (in RGB/Hex)
* Just like when you are snipping，press `C` to copy the color value of the pixel

