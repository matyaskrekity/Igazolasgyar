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

### 🩹 Igazolásgyár: egy sor az Excelben, egy kész dokumentum

![Igazolásgyár fül](kepek/igazolasgyar.png)

- Minden sorból külön Word vagy PDF készül, vagy egyetlen összefűzött fájl.
- Megőrzi a sablon betűtípusát, méretét és színeit.
- Generálás előtt szól, ha üres vagy azonos nevet, illetve hibás email címet talál.
- Van gyors előnézet és egy darabos tesztminta.

### 📧 Emailgyár: mindenki a saját fájlját kapja

![Emailgyár fül](kepek/emailgyar.png)

- A fájlokat név alapján párosítja a címzettekhez, és küldés előtt megmutatja, ki mit kap.
- Az emailbe is beírja a személyes adatokat, például: `Kedves {Név}!`
- Leállítás vagy bezárás után is tudja, kinek nem ment még ki a levél.
- A kiküldésről Excel-jelentés készül.

### 🏆 Oklevélgyár: szűrés, rendezés, oklevelek egyben

![Oklevélgyár fül](kepek/oklevelgyar.png)

- Egy nagy névsorból feltételek alapján külön Exceleket készít.
- A kiválogatott sorokból egy Word-fájlba teszi az okleveleket, és kérésre PDF-et is ad.
- Két minta sablon van mellékelve.

## Így készíts sablont

1. **Excel:** az első sorban legyenek az oszlopnevek, például `Név`, `Email`, `Dátum`.
2. **Word:** ahová adat kerül, oda írd kapcsos zárójelben az oszlop nevét:

   > Igazolom, hogy **{Név}** részt vett az eseményen. Kelt: {Dátum}

3. A programban válaszd ki a kettőt és egy célmappát, majd kattints a **Generálás Indítása** gombra.

Az ékezet és a kis- vagy nagybetű nem számít: a `{nev}` a `Név` oszlopból is kitöltődik.

## Email küldés beállítása

Csak akkor kell, ha a programból szeretnél emailt küldeni. A saját fiókoddal jelentkezel be, a legegyszerűbben egy Gmailben létrehozott 16 jegyű kóddal: **[lépésről lépésre](EMAIL_BEALLITAS.md)**.

Első alkalommal használd a **Teszt email saját magamnak** gombot.

## Hol vannak az adataim?

- A program **üresen indul**: nincs benne mentett fiók, jelszó, névsor vagy beállítás.
- A beállításaid és a belépésed csak a saját gépeden, a program mappájában tárolódnak.
- Ezt a mappát így nyitod meg: jobb klikk az asztali ikonra → **Fájl helyének megnyitása**.
- **A programmappát ne add tovább**, mert abban benne vannak a te adataid. Ha másnak is kell a program, ezt az oldalt küldd el neki; kódot attól kérjen, akitől te kaptad.

## Frissítés

Kattints a program tetején a **🔄 Frissítés keresése** gombra. Ha van új verzió, a program letölti és újraindul. A beállításaid megmaradnak.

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
