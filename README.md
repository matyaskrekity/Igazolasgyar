# Igazolásgyár

A program belső, vöröskeresztes használatra készült, kérlek, úgy kezeld!

Windowsos és Mac-program, amely egy Excel-névsorból és egy Word-sablonból **elkészíti mindenki igazolását vagy oklevelét, és emailben ki is küldi**. Elsősegélynyújtó versenyt is szervezhetsz vele.

**A telepítéshez személyes kód kell.** Attól kapod, akitől ezt az oldalt.

## ⬇ Letöltés

| Géped | Telepítő |
|---|---|
| **Windows** | **[Igazolasgyar-telepito.exe](../../releases/latest/download/Igazolasgyar-telepito.exe)** |
| **Mac** (M1 vagy újabb, legalább macOS 14) | **[Igazolasgyar-telepito.dmg](../../releases/latest/download/Igazolasgyar-telepito.dmg)** |

A telepítő kicsi, a programot és a PDF-készítőt telepítés közben tölti le (pár száz MB), ezért internet kell hozzá.

## Telepítés Windowsra

1. Töltsd le és indítsd el a telepítőt.
2. Ha a Windows kék ablakkal figyelmeztet: **További információ → Futtatás mindenképpen**. Azért jelenik meg, mert a programnak nincs fizetős digitális aláírása.
3. Illeszd be a személyes kódodat, és kattints a **Telepítés** gombra.

A program magától elindul, és ikont kap az asztalon.

## Telepítés Macre

Apple-processzoros (M1 vagy újabb) Mac kell, legalább macOS 14 (Sonoma), és kb. 2 GB szabad hely. Intel-processzoros Macen nem fut.

1. Töltsd le és nyisd meg a telepítőt. Az **Először ezt olvasd el** fájl rajzokkal mutatja a következő lépéseket.
2. Kattints duplán a telepítőre. A figyelmeztetésnél nyomd meg a **Kész** gombot (ne az „Áthelyezés a Kukába” gombot).
3. **Apple menü → Rendszerbeállítások → Adatvédelem és biztonság**, görgess le a **Biztonság** részhez, és nyomd meg a **Megnyitás mindenképp** gombot. Körülbelül egy óráig látszik; ha eltűnt, indítsd el újra a telepítőt.
4. Jelszó vagy Touch ID, majd újra **Megnyitás mindenképp**.
5. Illeszd be a személyes kódodat, és nyomd meg a **Telepítés** gombot.

A figyelmeztetés azért jelenik meg, mert a programnak nincs fizetős Apple-aláírása. Engedélyezni csak egyszer kell. A program az **Alkalmazások** mappába kerül, onnan a Dockra húzható.

## A személyes kód

A kódot többször nem kell beírnod. **A kódod csak a tiéd, ne add tovább.** Van olyan kód, ami csak egy ideig érvényes: ha lejárt, a program új kódot kér.

## Mit tud?

Alapból sötét módban indul, a **⚙ Beállításokban** átválthatsz világosra. Ha elakadsz, a **❓** gomb minden fülön elmondja, mi mire való, és egy kipróbálható mintát is ad.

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
- Kész sablonok vannak mellékelve.

### 🚑 Versenygyár: elsősegélynyújtó verseny egy helyen

![Versenygyár, Csapatok oldal](kepek/versenygyar.png)

- Állomások, sérültek, csapatok és segítők, kész mintából is indítva.
- Kinyomtatja a forgatókönyveket, a pontozólapokat és a kelléklistát.
- A pontokból kiszámolja a helyezést, és elkészíti az okleveleket és az emléklapokat.
- Közös mappában többen is dolgozhattok ugyanazon a versenyen, és látod, ki hol tart.
- Minden adat Excelben van, így a program nélkül is megnyithatod.

### Ami még jól jön

- A fájlokat és mappákat be is húzhatod az egérrel, és Google Táblázat linkjét is beillesztheted.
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
- A beállításaid és a belépésed csak a saját gépeden tárolódnak.
- **Windowson** a program mappájában vannak. Így nyitod meg: jobb klikk az asztali ikonra → **Fájl helyének megnyitása**.
- **Macen** a `~/Library/Application Support/Igazolasgyar` mappában vannak, a jelszavakat a Kulcskarika titkosítja.
- **A programmappát ne add tovább**, mert abban benne vannak a te adataid. Ha másnak is kell a program, ezt az oldalt küldd el neki; kódot attól kérjen, akitől te kaptad.

## Frissítés

A program induláskor szól, ha van új verzió. Te is megnézheted: jobb felül **⚙ → Általános → 🔄 Frissítés keresése**. Frissítéskor a program letölti az újat és újraindul, a beállításaid megmaradnak.

Hogy miben új a mostani verzió, azt a [kiadás oldalán](../../releases/latest) olvashatod.

## Gyakori gondok

| Mit látsz? | Mit tegyél? |
|---|---|
| „Ez nem személyes kód” | Másold be újra az egész kódot: 8 darab, négy karakteres csoportból áll. |
| „Ez a kód nem érvényes, vagy letiltották” | Kérj újat attól, akitől a kódot kaptad. |
| Lejárt a kód | Kérj hosszabbítást vagy új kódot attól, akitől a kódot kaptad. |
| Macen „nem tudja ellenőrizni” az Apple | Lásd fent: **Telepítés Macre**, 2–4. lépés. |
| Megszakadt a letöltés | Ellenőrizd az internetet, és kattints újra a **Telepítés** gombra. |
| Nem készül PDF | Macen futtasd újra a telepítőt. Windowson a programmappában ott kell lennie a `LibreOffice` mappának az `Igazolasgyar.exe` mellett. |
| „Azonos név – nem küldhető” | Két embernek ugyanaz a neve, de más az email címe. Adj az Excelhez egyedi oszlopot (például név + születési év), és mindkét fülön azt válaszd név oszlopnak. |
| Sikertelen bejelentkezés | A 16 jegyű kódot írd be, ne a rendes jelszavadat. |
| A `{mező}` benne marad a dokumentumban | Az Excelben nincs ilyen nevű oszlop. |

## Felhasznált program

A PDF-eket a telepítővel érkező [LibreOffice](https://www.libreoffice.org) készíti (MPL 2.0 licenc). Windowson a licencszövege a programmappában, a `LibreOffice` mappában található.
