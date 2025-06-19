# Uporabniški primeri

V nadaljevanju je predstavljenih pet najpogostejših načinov uporabe sistema *M-busi*, ki omogočajo uporabnikom interakcijo z digitalnim dvojčkom mestnega avtobusnega sistema. Vsak primer je strukturiran kot tutorial: vključuje cilj uporabnika, postopke uporabe ter rezultat.

---

## Primer 1: Prijava v sistem

**Kaj želi uporabnik narediti:**  
Dostopati do nadzorne plošče, kjer lahko uporablja funkcionalnosti (npr. Live Map, Delays, Occupancy).

**Koraki izvedbe:**  
1. Na začetni strani klikne na »Prijava« ali »Registracija«.
2. Pri registraciji vnese: ime, e-naslov, geslo.
3. Pri naslednjih prijavah se vpiše z e-naslovom in geslom.
4. Po uspešni prijavi je preusmerjen na dashboard, kjer se prikaže stranski meni.

**Rezultat:**  
Uporabnik vidi aplikacijo z meniji (Live Map, Delays, Graphs, Settings) in lahko takoj prične z uporabo funkcionalnosti.

---

## Primer 2: Pregled trenutnih avtobusov na zemljevidu

**Kaj želi uporabnik narediti:**  
Spremljati avtobuse v živo na interaktivnem zemljevidu.

**Koraki izvedbe:**  
1. Po prijavi se privzeto prikaže zavihek Live Map.
2. V stranskem meniju izbere želeno linijo.
3. Sistem izriše linijo, pripadajoče postaje in približno lokacijo avtobusa, ki se osvežuje vsako sekundo.

**Rezultat:**  
Na zemljevidu se prikaže simulirana lokacija avtobusa, postaje in pot linije, kar omogoča realnočasovno spremljanje.

---

## Primer 3: Dodajanje zamude za postajo

**Kaj želi uporabnik narediti:**  
Sporoči zamudo avtobusa za določeno postajo.

**Koraki izvedbe:**  
1. V zavihku Delays v stranskem meniju izbere linijo in postajo.
2. Klikne na rumeni gumb za vnos zamude.
3. Vpiše število minut zamude (poljubna vrednost).
4. Klikne »Potrdi«.

**Rezultat:**  
Zamuda se shrani v bazo podatkov (entiteta Delays) skupaj z ID-jem uporabnika. Kasneje se lahko uporablja za statistike ali prikaz na zemljevidu.

---

## Primer 4: Ročno dodajanje postaje (desktop aplikacija)

**Kaj želi uporabnik narediti:**  
Dodati novo postajo v sistem prek namizne aplikacije.

**Koraki izvedbe:**  
1. V aplikaciji klikne na gumb "Add +" v stranskem meniju.
2. V zgornjem spustnem meniju izbere "Stop".
3. Prikažejo se vnosna polja (ime postaje, geolokacija, id-ji ...).
4. Izpolni polja in klikne "Shrani" na dnu.

**Rezultat:**  
Nova postaja je zapisana v bazo in postane vidna v vseh povezanih prikazih (zemljevid, seznami, urejanje itd.).

---

## Primer 5: Scrape in uvoz podatkov v bazo (desktop aplikacija)

**Kaj želi uporabnik narediti:**  
Uvoziti najnovejše podatke o linijah, postajah in voznih redih s spletne strani Marprom.

**Koraki izvedbe:**  
1. V DatabaseConnector.kt preveri a je povezava nastavljena na pravilno podatkovno bazo.
2. Uporabnik požene aplikacijo in v stranskem meniju izbere "Scraper".
3. Nato izbere možnost "Scrape and direct import".
4. Klikne gumb "Poženi scraper in importaj v bazo".
5. Sistem prikaže animacijo "Čakaj . . .", vsi gumbi se onemogočijo.
6. Po zaključku se prikaže ustrezno sporočilo (uspeh ali napaka).

**Rezultat:**  
Podatki (linije, postaje, vozni redi) so osveženi v bazi PostgreSQL, brez potrebe po ročni obdelavi datotek.
