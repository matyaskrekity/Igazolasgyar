# Igazolásgyár

A program belső, vöröskeresztes használatra készült, kérlek, úgy kezeld!

Windowsos program, amely egy Excel-névsorból és egy Word-sablonból **elkészíti mindenki igazolását vagy oklevelét, és emailben ki is küldi**.

**A telepítéshez személyes kód kell.** Attól kapod, akitől ezt az oldalt.

## [⬇ Telepítő letöltése (Windows)](../../releases/latest/download/Igazolasgyar-telepito.exe)

A telepítő kb. 20 MB, a programot és a PDF-készítőt telepítés közben tölti le (kb. 300 MB).

## Telepítés

1. Töltsd le és indítsd el a telepítőt.
2. Ha a Windows kék ablakkal figyelmeztet: **További információ → Futtatás mindenképpen**. Azért jelenik meg, mert a programnak nincs fizetős digitális aláírása.
3. Illeszd be a személyes kódodat, és kattints a **Telepítés** gombra.

A program magától elindul, és ikont kap az asztalon. A kódot többször nem kell beírnod. **A kódod csak a tiéd, ne add tovább.**

## Mit tud?

Alapból sötét módban indul, a **☰** menüben átválthatsz világosra. Ha elakadsz, a **❓** gomb minden fülön elmondja, mi mire való, és egy kipróbálható mintát is ad.

### 🩹 Igazolásgyár: egy sor az Excelben, egy kész dokumentum

![Igazolásgyár fül](kepek/igazolasgyar.png)

- Minden sorból külön Word vagy PDF készül, vagy egyetlen összefűzött fájl.
- Megőrzi a sablon betűtípusát, méretét és színeit.
- Generálás előtt szól, ha üres vagy azonos nevet, illetve hibás email címet talál.
- Az **Előnézet** gomb megmutatja, mi kerül a mezőkbe, és egy tesztmintát is készít.
- Kihagyhatsz embereket anélkül, hogy az Excelt átírnád.
- A kész dokumentumokat ki is nyomtathatod, vagy egy gombbal átviheted az Emailgyárba.

### 📧 Emailgyár: mindenki a saját fájlját kapja

![Emailgyár fül](kepek/emailgyar.png)

- A fájlokat név alapján párosítja a címzettekhez, és küldés előtt megmutatja, ki mit kap.
- Az emailbe is beírja a személyes adatokat, például: `Kedves {Név}!`
- Lehet benne félkövér és dőlt szöveg, link, aláírás, és olyan melléklet, amit mindenki megkap.
- Időzítheted a küldést. Addig a program maradjon nyitva, a gép pedig ébren.
- Megjegyzi, kinek mit küldtél, és szól, ha valaki ugyanazt már megkapta.
- Leállítás vagy bezárás után is tudja, kinek nem ment még ki a levél.
- A kiküldésről Excel-jelentés készül.

### 🏆 Oklevélgyár: szűrés, rendezés, oklevelek egyben

![Oklevélgyár fül](kepek/oklevelgyar.png)

- Egy nagy névsorból feltételek alapján külön Exceleket készít.
- A kiválogatott sorokból egy Word-fájlba teszi az okleveleket, és kérésre PDF-et is ad.
- Két minta sablon van mellékelve.

### Mindhárom fülön

- A fájlokat és mappákat be is húzhatod az egérrel.
- A gyakori beállításaidat az Igazolásgyárban és az Emailgyárban **profilként** elmentheted, és egy kattintással visszatöltheted.

<details>
<summary>Így néz ki világos módban</summary>

![Igazolásgyár világos módban](kepek/vilagos.png)

</details>

## Így készíts sablont

1. **Excel:** az első sorban legyenek az oszlopnevek, például `Név`, `Email`, `Dátum`.
2. **Word:** ahová adat kerül, oda írd kapcsos zárójelben az oszlop nevét:

   > Igazolom, hogy **{Név}** részt vett az eseményen. Kelt: {Dátum}

3. A programban válaszd ki a kettőt és egy célmappát, majd kattints a **Generálás** gombra.

Az ékezet és a kis- vagy nagybetű nem számít: a `{nev}` a `Név` oszlopból is kitöltődik. A `{mai_dátum}` mezőhöz nem kell oszlop, oda magától a mai dátum kerül.

## Email küldés beállítása

Csak akkor kell, ha a programból szeretnél emailt küldeni. A saját fiókoddal jelentkezel be, a legegyszerűbben egy Gmailben létrehozott 16 jegyű kóddal: **[lépésről lépésre](EMAIL_BEALLITAS.md)**.

Első alkalommal használd a **Teszt magamnak** gombot.

## Hol vannak az adataim?

- A program **üresen indul**: nincs benne mentett fiók, jelszó, névsor vagy beállítás.
- A beállításaid és a belépésed csak a saját gépeden, a program mappájában tárolódnak.
- Ezt a mappát így nyitod meg: jobb klikk az asztali ikonra → **Fájl helyének megnyitása**.
- **A programmappát ne add tovább**, mert abban benne vannak a te adataid. Ha másnak is kell a program, ezt az oldalt küldd el neki; kódot attól kérjen, akitől te kaptad.

## Frissítés

A program induláskor szól, ha van új verzió. Te is megnézheted: jobb felül **☰ → 🔄 Frissítés keresése**. Frissítéskor a program letölti az újat és újraindul, a beállításaid megmaradnak.

Hogy miben új a mostani verzió, azt a [kiadás oldalán](../../releases/latest) olvashatod.

## Gyakori gondok

| Mit látsz? | Mit tegyél? |
|---|---|
| „Ez nem személyes kód” | Másold be újra az egész kódot: 8 darab, négy karakteres csoportból áll. |
| „Ez a kód nem érvényes, vagy letiltották” | Kérj újat attól, akitől a kódot kaptad. |
| Megszakadt a letöltés | Ellenőrizd az internetet, és kattints újra a **Telepítés** gombra. |
| Nem készül PDF | A programmappában ott kell lennie a `LibreOffice` mappának az `Igazolasgyar.exe` mellett. |
| „Azonos név – nem küldhető” | Két embernek ugyanaz a neve, de más az email címe. Adj az Excelhez egyedi oszlopot (például név + születési év), és mindkét fülön azt válaszd név oszlopnak. |
| Sikertelen bejelentkezés | A 16 jegyű kódot írd be, ne a rendes jelszavadat. |
| A `{mező}` benne marad a dokumentumban | Az Excelben nincs ilyen nevű oszlop. |

## Felhasznált program

A PDF-eket a telepítővel érkező [LibreOffice](https://www.libreoffice.org) készíti (MPL 2.0 licenc). A licencszövege a programmappában, a `LibreOffice` mappában található.
