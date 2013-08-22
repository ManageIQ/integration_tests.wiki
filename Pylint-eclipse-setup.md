## Prereqs

PyDev installed in Eclipse

PyLint installed in virtualenv used as Eclipse PyDev interpreter
* pip install pylint 

## In Eclipse
* Window -> Preferences
  * PyDev
    * PyLint
      * Check 'Use pylint'
      * Check 'Redirect pylint output to console'
      * Location of pylint: /path/to/virtualenv/lib/python2.7/site-packages/pylint/lint.py

### Error levels:
* FATAL -> Error
* ERRORS -> Error
* WARNINGS -> Warning
* CONVENTIONS -> Warning
* REFACTOR -> Info

Once all this is set up, in your Problems tab, you should see warnings and errors show up