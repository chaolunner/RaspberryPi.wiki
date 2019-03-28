The Python IDE for Professional Developers.

Remote Raspberry Pi
---

- Download [PyCharm Professional](https://www.jetbrains.com/pycharm/) - only professional version have remote function

- Open `PyCharm -> Preferences -> Project Interpreter`

- Click the Gear Icon and select `Show All... -> + -> SSH Interpreter`, then you can see the following interface

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pycharm-interpreter-remote.png]]

- Enter the password, default is "raspberry"

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pycharm-interpreter-password.png]]

- Choose you want to used Python version

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pycharm-interpreter-version.png]]

- When you have finished setting it up, it should be as follows

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pycharm-interpreter-completed.png]]

- Open `Tools -> Deployment -> Configure -> Connection`, Fill in as follows

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pycharm-connection.png]]

- Open `Tools -> Deployment -> Configure -> Mappings`, Fill in as follows

  `Deployment path` the recommended directory is `/Desktop/py`

  [[https://github.com/chaolunner/RaspberryPi/wiki/images/pycharm-mappings.png]]

- Click `Tools -> Deployment -> Upload to pi@<IP>`, if you dont want to do this step every time before run, you can enable `Tools -> Deployment -> Automatic Upload (always)`

- Click `Run -> Run '...'` or use shortcuts `Ctrl` + `R`, run the program

Quick Start
---

- [Python Code Insight](https://www.jetbrains.com/help/pycharm/python-code-insight.html) (Ctrl + Q)

- [Reformatting Source Code](https://www.jetbrains.com/help/pycharm/reformatting-source-code.html) (Ctrl + Alt + L)

- [Menus and Toolbars](https://www.jetbrains.com/help/pycharm/menus-and-toolbars.html) (select **View | Toolbar** - Show/Hide Forward and Back Buttons)

- [Creating and Running setup.py](https://www.jetbrains.com/help/pycharm/creating-and-running-setup-py.html) (choose **Tools | Create setup.py**)

- [Using quick fix](https://www.jetbrains.com/help/pycharm/product-refactoring-tutorial.html#0ace46c1) (Alt + Enter)

- [Running Inspections](https://www.jetbrains.com/help/pycharm/running-inspections.html) (choose **Code | Inspect Code**)

[Incomplete suggestion list for "gpiozero" library](https://youtrack.jetbrains.com/issue/PY-32894)
---

It could be solved with pyi stubs. With more details to see:

  - [Type Hinting in PyCharm](https://www.jetbrains.com/help/pycharm/type-hinting-in-product.html)

  - [Configuring Folders Within a Content Root](https://www.jetbrains.com/help/pycharm/configuring-folders-within-a-content-root.html)

  - [Content Root](https://www.jetbrains.com/help/pycharm/content-root.html)
