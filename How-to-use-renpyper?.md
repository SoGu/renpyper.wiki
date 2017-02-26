# Getting the files
Currently, the only way to obtain the files is to get them from the GitHub repository directly. However, standalone downloads are planned for the future, starting with renpyper 0.1.

If you download renpyper, you get files in the following structure:
- `characters` directory
- `events` directory
- `persmodel` directory
- `unit_tests` directory
- `init_renpyper.rpy`
- `.gitignore`
- `LICENCE.txt`
- `README.md`

# Using renpyper
1 To start a project that utilizes renpyper, first start a standard Ren'Py project or just use your current project.

2 Copy at least the files `init_persmodel.rpy` and the directories `characters`, `events` and `persmodel` into your project directory. Your project directory is something like `renpy-6.99.12.1-sdk\main_app\game\`.

3 Do **not** copy the `unit_tests` folder as this one is only used for testing purposes.

4 Put the following line directly after the `start` label of your Ren'Py game script:

    label start:
        $ call renpyper_init

5 And that's it already. Now you can use renpyper. If you don't know where to go from here, probably look at the tutorial.