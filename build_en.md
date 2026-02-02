# How to build

The Potatix ​​Engine is not compiled by default, so a Python interpreter is required to run it. Therefore, it must be built before use.
> Note: This guide assumes basic knowledge of the command line or console.

#### Steps to build
1. Install [Git](https://git-scm.com)
2. Install [Python](https://www.python.org)
3. Create a folder, open the command prompt or console, and navigate to the folder
4. Clone this repository with this command: `git clone https://github.com/Balx13/Potatix_Engine.git`
5. Navigate to the cloned folder
4. Install Pyinstaller and python-chess with this command: `python -m pip install pyinstaller chess`
5. Run this command:
* Linux/MacOS: `pyinstaller --onefile --name PotatixEngine --icon=logo/PotatixEngine_logo128px.png --add-data "scr:scr" scr/main.py`
* Windows: `pyinstaller --onefile --name PotatixEngine --icon=logo/PotatixEngine_logo128px.png --add-data "scr;scr" scr/main.py`
7. The build will appear in the *dist* folder!