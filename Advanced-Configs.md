These are settings without user interface. Please config with caution.

---

Steps：

1. Close Snipaste
1. Open config.ini with any text editor
1. Add corresponding lines of settings under the correct group (the name in between square brackets) (text behind the semicolon is only comments)
1. Save and close config.ini
1. Open Snipaste

---

**[General]**

    ; Set the history directory (since 1.8.2)
    ; Snipaste will not create the folder for you. Please make sure it exists, otherwise "./history" will be used
    ; Slash should be / or \\
    ; No need to use quotes if there exists spaces in the path; do not support non-English characters
    ; Examples for relative paths:
    ; abc
    ; ./abc
    ; ../abc
    ; Examples for absolute paths:
    ; D:/configs/sphistory
    ; D:\\abc def\\history

**history_dir=c:/abc**

    ; Hide the tray icon (since 1.8)
    ; Note that if set to true, you will not be able to safely quit Snipaste manually
    ; If you exit Snipaste with Process Manager, it could damage the history files, which means you would not be able to restore your previous image windows
    ; Therefore, I suggest you not to add this line
    ; Valid vaules: true, false

**hide_tray_icon=true**

    ; Run with high process priority (since v1.8.4)
    ; Windows ONLY
    ; Valid values：true, false

**high_process_priority=true**

---

**[snip]**

    ; Do not omit sythesized key 'C' (since v1.8.4)
    ; Some of the dictionary programs sends synthesized Ctrl+C when mouse left button is released. So Snipaste needs to omit the synthesized 'C' to make snipping work properly.
    ; If this function, to the contrary, annoys you (for example, a GoldenDict user), you may set this option to true
    ; Windows ONLY
    ; Valid vaules：true, false

**do_not_omit_synthesized_c=true**