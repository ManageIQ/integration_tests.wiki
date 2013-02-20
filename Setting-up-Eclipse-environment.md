# Setting up Eclipse to work with py.test

## Prerequisites

1. Have a python virtualenv set up. Refer to the README.md.
2. Have Eclipse installed.
3. Clone the project into your eclipse workspace directory.

## Steps

1. From the Eclipse Marketplace (Help -> Eclipse Marketplace...), install PyDev and EGit.
2. Create a new project. Select PyDev Project.
3. Type in the name of the project. In this case, 'manageiq.tests'.
4. Click on the link that reads "Click here to configure an interpreter not listed."
5. Select "New..."
6. Give it a name, then browse to the python executable in your virtualenv. Click ok.
7. When the next dialog appears, select "Proceed anyway"
8. Now, click on "New Folder". Select <virtualenv>/lib/python2.7 and click ok.
9. Click ok again.
10. You will be back on the project creation dialog. Select the interpreter dropdown and select your virtualenv interpreter.
11. Select "Finish"
12. You should now have a project.
13. Again, create a new PyDev project. This time, for name of project, type 'manageiq.pages'.
14. This time, you will uncheck the default location checkbox, and put in the path to the manageiq.pages submodule (<workspace>/manageiq.tests/manageiq.pages).
15. Select your virtualenv interpreter again, then click Finish.
16. Now that you have your two projects, you will want to connect them with git. Right-click the manageiq.tests project, and select Team -> Share project...
17. Select git, then Next, then Finish. 
18. Repeat for the manageiq.pages project.

## Setup a run configuration

1. Right-click the manageiq.tests project, and select Run As -> Run configurations...
2. Click the Python Run entry on the left pane, and then click the "Add New" icon (Document with a +)
3. Type in a name
4. Select the project (manageiq.tests)
5. For main module, select the test script you want to run, e.g. tests/test_navigation.py
6. Go to the arguments tab
7. In the VM arguments pane put in "-m pytest --driver=chrome --credentials=credentials.yaml --untrusted -s"
8. Go to the interpreter tab. Click on the button to show you the command it will run. Make sure this looks right, i.e. it points to the correct virtualenv.
9. Click Close.

You now have a run configuration for running the tests in chrome. You can now clone that run configuration for any other variations you want to create, like one for Firefox. Select the new run configuration, and if it worked, then congratulations!