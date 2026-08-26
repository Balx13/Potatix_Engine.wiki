# Játékstílusok
A Potatix Engine képes játékstílusokat betölteni. Vannak beépített stílusok, és egyéni stílusok.
## Beépített stílusok
Az alábbi beépített stílusok érhetők el:
* `None` - Nincs stílus, objektív játék
* `attacker` - közvetlen támadás, aktivitás
* `defender` – királybiztonság, stabilitás, védekezés
* `positional_player` – gyalogstruktúra, jó figurapozíciók
* `dynamic_player` – aktivitás, mobilitás, dinamikus egyensúlytalanságok
* `solid_player` – biztonságos, strukturált, kockázatkerülő
* `endgame_oriented` – végjátékra és hosszú távú pozíciós előnyökre épít
* `counter_attacker` – ellenjátékból, az ellenfél hibáira építve támad
> Megjegyezendő, hogy nem tesztelt, hogy egy stílus pontosan mennyire változtatja meg a motor lépéseit.
## Egyéni stílisok:
A Potatix Engine az egyéni stílusokat a custom_styles.json fájlban fogja keresni. A [Minta fájlban](https://github.com/Balx13/Potatix_Engine/blob/main/custom_styles.json) leírt formátumban kell megadni az egyéni játékstílusokat. Az egyéni stílusok neve elé a motor beilleszt egy `Custom_` előtagot.

## A stílusok beállítása

### Az elérhető stílusok lekérése
Az `uci` parancsot beírva meg fog jelenni az összes elérhető beállítás:
```
id name Potatix Engine
id author Balazs Andre
option name MultiPV type spin default 1 min 1 max 64
option name MaxDepth type spin default 100 min 1 max 100000
option name TTSize type spin default 1000000 min 1 max 100000000
option name GameStyle type combo default None var Attacker var Defender var Positional_player var Dynamic_player var Solid_player var Endgame_oriented var Counter_attacker var None
uciok
```
Itt az utolsó előtti sor, az `option name GameStyle` mondja meg, hogy milyen stílusok elérhetők. Az alapértelmezett stílus a `None`. A jelenlegi pédában elérhető stílusok: `None`, `Attacker`, `Defender`, `Positional_Player`, `Dynamic_player`, `Solid_player`, `Endgame_oriented`, `Counter_attacker`.

### Egy stílus beállítása.
A kiválasztott játékstílus a `setoption name GameStyle value <style>` paranccsal érhető al, ahol a <style> a kiválasztott stílus. 
Példa: `setoption name GameStyle value Attacker`.