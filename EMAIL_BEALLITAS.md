# Email-fiók beállítása (Emailgyár)

A legegyszerűbb a **16 jegyű alkalmazásjelszó**. Ez egy külön kód csak ehhez a programhoz, nem a rendes jelszavad, és bármikor visszavonhatod.

## Gmail, 16 jegyű kóddal (ajánlott)

1. Kapcsold be a kétlépcsős azonosítást: https://myaccount.google.com/security
2. Nyisd meg: https://myaccount.google.com/apppasswords
3. Adj meg egy nevet, például „Igazolásgyár”, és hozd létre a kódot.
4. A programban: **Emailgyár → Bejelentkezés → 16 jegyű alkalmazásjelszóval**. Írd be az email címedet és a kódot. A szóközök nem számítanak.

## Outlook / Hotmail, 16 jegyű kóddal

1. Kapcsold be a kétlépcsős azonosítást: https://account.microsoft.com/security
2. Biztonság → Speciális biztonsági beállítások → Alkalmazásjelszavak → Új alkalmazásjelszó.
3. A programban ugyanúgy jelentkezz be, mint a Gmailnél.

A Microsoft sok fióknál letiltotta ezt a belépési módot. Ha hibát kapsz, használj Gmail-fiókot, vagy munkahelyi fióknál kérdezd meg a rendszergazdát.

## Google-gombos belépés (haladóknak, nem kötelező)

Ehhez saját, ingyenes Google-azonosító kell:

1. Nyisd meg: https://console.cloud.google.com, és hozz létre egy projektet.
2. Kapcsold be a **Gmail API**-t.
3. Az OAuth hozzájárulási képernyőnél válaszd a külső (External) típust, és add hozzá magadat tesztfelhasználónak.
4. Hozz létre egy **OAuth Client ID**-t, a típusa legyen **Desktop app**.
5. A programban: **Bejelentkezés → ⚙ Google beállítások**, és másold be a Client ID-t és a Client Secretet.

Teszt állapotú Google-projektnél általában 7 naponta újra be kell jelentkezni.

## Ha nem sikerül

- **Sikertelen bejelentkezés:** szinte mindig a rendes jelszót írták be a 16 jegyű kód helyett, vagy nincs bekapcsolva a kétlépcsős azonosítás.
- **Nem csatlakozik:** ellenőrizd az internetet, és hogy a tűzfal engedi-e a 465-ös (Gmail) és az 587-es (Outlook) portot.

## Hol tárolódnak az adataid

Csak a saját gépeden: Windowson a program mappájában, Macen a `~/Library/Application Support/Igazolasgyar` mappában. A 16 jegyű kódot a Windows, Macen a Kulcskarika titkosítja, így más gépen nem fejthető vissza. A Google-belépés adatai titkosítás nélkül vannak ott, ezért **a programmappát ne add tovább másnak**: a letöltőoldal linkjét küldd el neki.
