# Adaptív mód
A Potatix Engine adptívan alkalmazkodik az ellenfeléhez, és ahhoz igazítja a keresét. \
Ez a wiki oldal leírja az adaptív mód megfelelő használatát.


Ahhoz, hogy az adaptív mód megfelelően működjön, a GUI-nak a `position startpos moves <move> <move> ... ` paranccsal kell átadnia az aktuális állást, és minden új, a legutóbbitól független állás megadása előtt az `ucinewgame` paranccsal alaphelyzetbe kell állítania a motort.

Az adaptív mód ki- és bekapcsolása a  setoption name `AdaptiveMode value <true/false>` paranccsal lehetséges.
