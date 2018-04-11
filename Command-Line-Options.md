Command line options can be used to call some of the functions of Snipaste, but require one instance of Snipaste already running in the background, except for commands marked with a `*` (e.g. `--config`).

In other words, if Snipaste is not running, these options will be ignored.

> This document only applies to **Snipaste 1.16** and above. For older versions, please refer to the built-in manual.

# Usage
    snipaste.exe [OPTION]

> For example：
>
> Set the target of a shortcut (.lnk) to `/path/to/your/Snipaste.exe -snip --full`, or just run the command from another program, Snipaste will enter fullscreen capture mode.
>
> Note: The Microsoft Store version does not require specifying the path to executable, which means you can use CLI commands like `Snipaste snip --full`.

# Snip Options

    snip                             Start snipping
    snip --area X Y WIDTH HEIGHT     Start snipping with the snipping area's top-left corner
                                     set to (X, Y) and size set to WIDTH x HEIGHT
    snip --size WIDTH HEIGHT         Start snipping with the snipping area's size being
                                     WIDTH x HEIGHT and its center being the cursor position
    snip --full                      Start snipping with the snipping area set to fullscreen
    snip --last                      Start snipping with the snipping area being the same as
                                     the last successful snipping
    snip --delay-prompt              Start delayed snipping
    snip --delay TIME                Start snipping after TIME milliseconds

The above snip options can be combine with `--output` or `-o` to specify the output of the screenshot:

    -o pin                           Pin the screenshot to the screen
    -o clipboard                     Copy the screenshot
    -o quick-save                    Save the screenshot to the Quick Save folder
    -o file-dialog                   Show the file save dialog after the screenshot
    -o printer                       Send the screenshot to the printer
    -o success                       Save the screenshot to nowhere, but mark it as success
                                     A successful screenshot will be recorded (and can be reviewed)
                                     and can invoke Auto Save (if you have enabled that in the Preferences)

> For example:
>
> `snipaste.exe snip -o clipboard` means to copy the screenshot once you release the left mouse button when snipping, and
>
> `snipaste.exe snip --last -o pin` means to take a screenshot of your last snipped area and pin it to the screen.


# Paste Options

    paste                             Paste the clipboard content as an image window
                                      Note: no space is allowed before or after the comma.
    paste --clipboard                 Same as 'paste'
    paste --plain TEXT                Treat TEXT as plain text and paste it to the screen
                                      (double quote the text if it contains any space)
    paste --html TEXT                 Treat TEXT as HTML and paste it to the screen
                                      (double quote the text if it contains any space)
    paste --files FILE1 FILE2 ...     Paste image file FILE1, FILE2... to the screen
    paste --files FOLDER1 FILE1       Paste image file FILE1, FILE2, FILE3... to the screen 
      FILE2 FOLDER2 FILE3 ...         If FILE1 is a relative path, then it it relative to
                                      FOLDER1, while FILE3 is relative to FOLDER2.
                                      A FOLDER path should end with '/' or '\'.

The above paste options can be combine with `--pos` to specify the screen position of the floating window:

    --pos X Y                         specify the screen position of the top left corner of the image

# Other Options

    toggle-images                     Show/Hide all image windows
    show-images                       Show all image windows
    hide-images                       Hide al image windows
    switch-groups                     Show the list of image groups
    switch-group [GROUPNAME]          Switch to the first group named GROUPNAME
                                      (double quote the name if it contains any space)
                                      If no group name is specified, the next group will be switched to
    no-click-through                  Turn off the mouse-through mode of image windows
    toggle-click-through              Toggle the mouse-through mode of image windows
    whiteboard                        Enter whiteboard mode (Note: 'Esc to quit snipping' will be disabled;
                                      the toolbar will be automatically hidden, press Space key if you need it)
    --config=/path/to/config.ini      *Specify the path (absolute/relative) to the config file
                                      (double quote the path if it contains any space)
