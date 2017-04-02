This plugin is very much experimental at this point, so I would be very grateful if you report any issues or crashes. Currently only Linux/OSX 64-bit builds are present.

# Machine-Specific Steps

First things first. You need to tell this plugin where your standard libraries are located. Run the command

    Clara: Generate System Headers

from the command palette. You need a working clang compiler in order for this command to work! Save the results to your user settings by saving the presented file. You should run this command for every machine that you want to use this plugin on. It saves settings per user@machine, so that you can safely share your user settings in a Dropbox or a git repo.

Next thing for every machine is auto-complete triggers. Run the command

    Clara: Create Auto-Complete Triggers

to write the right completion triggers to your user directory. these two commands take care of machine-specific settings.

# Project-Specific Steps

Like most clang-enabled tools like clang-format  and clang-tidy, this plugin wants to know what your compilation commands are for every implementation file that you're compiling. This problem has come up so many times that people have invented a standard way to read your compilation commands. Basically, you must have a file called

    compile_commands.json

somewhere for your project. This is what is called a **compilation database**. In the future, formats other than JSON might be supported, but in practice all tools will write a JSON file describing all compilation commands that you pass to the compiler when you compile a target. Clara needs the directory where this file is located to give you precise auto-completion results. I solve this by requiring you to specify this directory in your `"settings"` dictionary of your `.sublime-project`. So, Clara will *probably only* work when you're in project mode in Sublime Text, and when you have the following key-value in your `"settings"` dictionary:

    "compile_commands": "<dir/to/your/compile_commands>"

Note that you could use Sublime variable substitutions like

    "compile_commands": "${project_path:folder}/build"

The `"compile_commands"` setting is consulted via a `sublime.Settings` object, so you could also put `"compile_commands"` in your user settings, but I don't recommend that for obvious reasons.

# How to Create a Compilation Database?

CMake can create a compilation database for you when you set the variable `CMAKE_EXPORT_COMPILE_COMMANDS` to `ON`. Specify it on the command line when you invoke CMake to configure your project or set it directly in your main CMakeLists.txt. I believe you need CMake version 3.0 for this, but I am not sure.

If you use a plain old Makefile, consider using [bear](https://github.com/rizsotto/Bear).

# Tweaking Auto-Completion Results

You can tweak the options by going to Preferences -> Packages Settings -> Clara -> Settings. Copy and paste some of the settings from the Default settings to your User settings and tweak them however you like. For instance, in the Default settings there is the line
```json
"include_brief_comments": true
```
which will embed brief doxygen comments in the auto-completer widget. You can disable that by adding
```json
"include_brief_comments": false
``` 
to your user settings.