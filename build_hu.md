# Hogyan kell buildelni

A Potatix Engine alapértelmezetten nincs lefordítva, így  Python interpreter szükséges a futtatásához. Ezért használat előtt buildelni kell.
lépések a buildhez
> Megjegyzés: Az útmutató feltételezi a parancssor vagy a konzol alapveő ismeretét.

#### Lépések a buildhez:
1. Telepítsd a [Git -et](https://git-scm.com)
2. Telepítsd a [Python -t](https://www.python.org)
3. Hozz létre egy mappát, nyisd meg a parancssort vagy a konzolt, és navigálj a mappához
4. Klónozd ezt a  repository-t ezzel a paranccsal: `git clone https://github.com/Balx13/Potatix_Engine.git`
5. Navigálj a klónozott mappába
4. Telepítsd a  Pyinstaller -t és a python-chess -t ezzel a paranccsal: `python -m pip install pyinstaller chess`
5. Futtasd ezt a parancsot:
* Linux/MacOS: `pyinstaller --onefile --name PotatixEngine --icon=logo/PotatixEngine_logo128px.png --add-data "scr:scr" scr/main.py`
* Windows: `pyinstaller --onefile --name PotatixEngine --icon=logo/PotatixEngine_logo128px.png --add-data "scr;scr" scr/main.py`
7. A build létrejön a  *dist* mappában!