The "supported" editor of choice for working on this project is [Sublime Text 2](http://www.sublimetext.com) (sublime). Of course you're free to use whichever editor helps you be the most productive, but the preponderance of Sublime users on the team make it the most useful target for our development environment setup documentation.

Getting Started
===============

Get sublime
-----------

To begin, sublime must be installed. It is distributed via a tarball from the [sublime download page](http://www.sublimetext.com/2). This tarball can be extracted anywhere. A likely place is in your home folder. Once extracted, run the `sublime_text` executable in the new directory to start the editor.

Configure sublime for Python
----------------------------

By default, sublime will attempt to autodetect indentation. When this autodetection fails, it will fall back to using 4-space tab stops, but using tabs instead of spaces. To easily address this, open any .py in the editor, and then select `Preferences > Settings - More > Syntax Specific - User` from the menu. This should open up `Python.sublime-settings`. In this file, enter the following options and save:

```json
{
    "detect_indentation": false,
    "rulers": [100],
    "tab_size": 4,
    "translate_tabs_to_spaces": true,
    "use_tab_stops": true
}
```

This will force python files to match our code style guidelines, which use spaces instead of tabs with an indentation of 4 spaces.

The `"rulers"` option will also draw a vertical line at 100 characters as a visual aid to keep lines from getting too long. Additional integer values can be added to the `"rulers"` list; it might be useful to also have a rule at 80 columns as a "soft limit", for example.

Package Control
---------------

Once sublime is up and running, we'll need to install some package management, which we'll be using hereafter to bring in sublime extensions. Follow the installation instructions [here](https://sublime.wbond.net/installation#st2). Be sure to follow the instructions for Sublime Text 2, not Sublime Text 3.

**Note**: When installing packages, it is sometimes necessary to restart sublime for the installed packages to initialize. For simplicity, it is probably easiest to restart sublime after installing any package. Restarting sublime after changing configuration files should not be necessary.

SublimeCodeIntel
----------------

Install the SublimeCodeIntel package. Select `Preferences > Package Control` from the program menu, then choose "Install Package". Enter "SublimeCodeIntel". Once installed, SublimeCodeIntel will provide autocompletion for imports and function/method calls.

SublimeCodeIntel will autodetect python names from project directories (visible in the sidebar) for autocompletion, but it won't detect builtins or installed libraries. To enable this, SublimeCodeIntel needs to be given a hint. It looks for config files in `.codeintel` directories inside of project directories, so we'll be putting the hint there. The `cfme_tests` directory is the perfect place for the `.codeintel` directory,  so ensure that the `cfme_tests` directory has been added to your current project. If not, `Project > Add Folder to Project...`, and select your `cfme_tests` directory.

Using your tool of choice (for example, a shell or sublime itself), make the `.codeintel` directory under `cfme_tests`. Inside that directory, create and edit the file `config` (`cfme_tests/.codeintel/config`). Like most sublime configuration files, the content of this file is a python dictionary. It looks very similar to JSON, which is used in most sublime configuration files, so be mindful of the different syntax. 

Insert the following:

```python
{
    "Python":
    {
        "codeintel_scan_files_in_project": True,
        "python": "/path/to/virtualenv/bin/python",
        "pythonExtraPaths":
        [
            "/path/to/virtualenv/lib/python2.7/site-packages"
        ]
    }
}
```

Remember to change the `/path/to/virtualenv` strings to be the actual path to your virtualenv. `"python"` should point to the virtualenv's python interpreter.

Relative paths can be used here, and will be relative to the project folder (in this case, `cfme_tests`), not the location of this config file. So, if `cfme_tests` is in the same directory as the virtualenv's `bin` and `lib` directory, The paths for `"python"` and `"pythonExtraPaths"` could start with `../bin` and `../lib`, respectively.

Flake8 Lint
-----------

Using Package Control, install the "Python Flake8 Lint" package. To apply our specific style exceptions to this package, edit the configuration. Via the menu, choose `Preferences > Package Settings > Python Flake8 Lint > Settings - User`. In the settings file that opens, enter our exceptions:

```json
{
	"pep8_max_line_length": 100,
	"ignore": ["E128"]
}
```

Flake8 lint will pop up every time you save a file, and does an excellent job of keeping you linted while you code.

Tailing Spaces
--------------

Using Package Control, install the "Trailing Spaces" plugin. This highlights trailing spaces so you can clean them up before flake8 sees them.

Sublime 3?
==========

Sublime Text 3 is currently in beta, and (like all other editors/IDEs) not currently supported by this project.