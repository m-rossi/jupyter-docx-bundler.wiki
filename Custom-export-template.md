By default `jupyter_docx_bundler` will use the the styles and format of a `reference.docx` by [pandoc](https://pandoc.org) when exporting.

This can be an issue because it uses the paper size `letter` as default. For example I prefer `A4`, because I'm from Germany.

If you want to modify it you need to provide one. I will walk you through the setps:

1. Download the reference docx-file with `pandoc -o reference.docx --print-default-data-file reference.docx`
2. Place it in default `--data-dir` of your os (taken from the [pandoc documentation](https://pandoc.org/MANUAL.html)):

    Specify the user data directory to search for pandoc data files. If this option is not specified, the default user data directory will be used. This is, in UNIX:
    ```
    $HOME/.pandoc
    ```
    in Windows XP:
    ```
    C:\Documents And Settings\USERNAME\Application Data\pandoc
    ```
    and in Windows Vista or later:
    ```
    C:\Users\USERNAME\AppData\Roaming\pandoc
    ```
3. Modify the `reference.docx` as you need it.
