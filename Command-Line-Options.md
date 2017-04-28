Command line options are supported since v1.10.0, which can be used to call some of the functions of Snipaste.

Note: `Snip Options` and `Paste Options` are effective if Snipaste is already running in the background.
In other words, if Snipaste is not running, those options will be ignored.

# Usage
    snipaste.exe [OPTION]

> For example：

> Set the target of a shortcut (.lnk) to `/path/to/your/Snipaste.exe --snip-full`, or just run the command from another program, Snipaste will enter fullscreen capture mode.

> Note: Combining the 'Snip Options' and 'Paste Options' are not supported for the moment.

# Snip Options

    --snip                            Start snipping
    --snip X Y WIDTH HEIGHT           Start snipping with the snipping area's top-left corner
                                      set to (X, Y) and size set to WIDTH x HEIGHT
    --snip WIDTH HEIGHT               Start snipping with the snipping area's size being
                                      WIDTH x HEIGHT and its center being the cursor position
    --snip-full                       Start snipping with the snipping area set to fullscreen
    --snip-last                       Start snipping with the snipping area being the same as
                                      the last successful snipping
    --snip-whiteboard                 Enter whiteboard mode (Note: 'Esc to quit snipping' will be disabled;
                                      the toolbar will be automatically hidden, press Space key if you need it)
    --snip-delay                      Start delayed snipping
    --snip-delay TIME                 Start snipping after TIME seconds

# Paste Options

    --paste [--at X,Y]                Paste the clipboard content as an image window
                                      Optionally (since v1.13), you can use '--at X,Y' to specify 
                                      the screen position of the topleft corner of the image,
                                      e.g. '--paste --at 100,200' will paste the image at (100,200).
                                      Note: no space is allowed before or after the comma.
    --paste-text TEXT [--at X,Y]      Treat TEXT as plain text and paste it to the screen
                                      (double quote the text if it contains any space)
    --paste-html TEXT [--at X,Y]                 Treat TEXT as HTML and paste it to the screen
                                      (double quote the text if it contains any space)
    --paste-files FILE1 FILE2 ...     Paste image file FILE1, FILE2... to the screen
      [--at X,Y]
    --paste-files FOLDER1 FILE1       Paste image file FILE1, FILE2, FILE3... to the screen 
      FILE2 FOLDER2 FILE3 ...         If FILE1 is a relative path, then it it relative to
      [--at X,Y]                      FOLDER1, while FILE3 is relative to FOLDER2.
                                      A FOLDER path should end with '/' or '\'.
    --images-toggle                   Show/Hide all image windows
    --images-show                     Show all image windows
    --images-hide                     Hide al image windows
    --switch-next                     Switch to the next image group
    --switch-to GROUPNAME             Switch to the first group named GROUPNAME (before v1.13, use --switch)
                                      (double quote the name if it contains any space)
    --no-click-through                Make all unclickable image windows clickable (since v1.12)

# Other Options

    --config=/path/to/config.ini      Specify the path (absolute/relative) to the config file (since v1.12)
                                      (double quote the path if it contains any space)
