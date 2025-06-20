# Prevajanje programskih jezikov

## 1. Feature: leksikalni analizator

**Namen implementacije**:  
Omogočiti razčlenjevanje vhodnega besedilnega opisa mesta v osnovne gradnike jezika (tokene), kot so ključne besede, identifikatorji, številke in simboli.

**Način implementacije**:  

* Uporaba determinističnega končnega avtomata za razpoznavanje različnih vrst tokenov (ključne besede, koordinate, številke, identifikatorji).

* Definicija pravil za bele znake, komentarje in napake.

* Generiranje tokenov s podatki o tipu, vrednosti in lokaciji (vrstica/stolpec) za potrebe nadaljnje obdelave.   

**Uporaba**:  
Primeri tokenov, ki jih lahko prebere: 
* BUILDING, ROAD, LINE, STATION

* Koordinata: (x, y)

* Številka: 5.0

* Identifikator: MainStreet


## 2. Feature: Sintaktični analizator

**Namen implementacije**:  
Na osnovi vhodnih tokenov konstruirati abstraktno sintaktično drevo (AST), ki predstavlja logično strukturo in hierarhijo entitet v mestu.

**Način implementacije**:  
* Implementacija rekurzivnega spustnega parserja skladno z ročno definirano slovnico DSL-ja.

* Slovnica podpira opis cest, zgradb, avtobusnih postaj in linij z definicijami.

* Ob odkritju sintaktičnih napak se generirajo ustrezna poročila z lokacijo in opisom napake.

**Uporaba**:  
AST sestavljen iz vozlišč različnih tipov: BuildingNode, RoadNode, StationNode, LineNode, itd.

## 3. Feature: Semantični analizator

**Namen implementacije**:  
Preveriti smiselnost in skladnost definicij v DSL-ju ter pripraviti AST za nadaljnjo prostorsko obdelavo in vizualizacijo.

**Način implementacije**:  
* Validacija referenc (npr. vsaka postaja uporabljena v liniji mora biti definirana).

* Preverjanje veljavnosti koordinat in podvojenih imen entitet.

* Implementacija dodatnih prostorskih analiz:

    * Ali se avtobusna postaja dotika določene linije.

    * Iskanje najbližje avtobusne postaje glede na neko točko.

    * Pridobitev vseh postaj znotraj določenega radija.

* Po semantični validaciji se AST prenese v GeoJSON format prek ASTtoGeoJsonConverter za uporabo v zemljevidih ali nadaljnjih analizah.

**Uporaba**:  
* Uporabnik napiše preprost DSL-skript za opis infrastrukture mesta.

* Orodje samodejno preveri veljavnost in omogoči vizualizacijo oz. poizvedbe.

---
# Principi programskih jezikov

## 1. **Feature Add - Dodajanje novih postajališč**

**Namen implementacije:**  
Omogočiti upravitelju ročno dodajanje novih avtobusnih postajališč prek uporabniškega grafičnega vmesnika.

**Način implementacije:**  
- Funkcionalnost je implementirana v datoteki `Add"Entity_name"Form.kt` z uporabo **Kotlin Compose**.
- Obrazec vključuje polja za vse parametre izbrane entitete.
- Ob kliku na gumb »Dodaj« se vneseni podatki neposredno shranijo v **lokalno PostgreSQL bazo** z uporabo povezave JDBC (ni API vmesnika).

**Uporaba:**  
Upravitelj zažene DataManager aplikacijo, izpolni obrazec z ustreznimi podatki postajališča in klikne »Dodaj«, s čimer se nova entiteta trajno shrani v bazo.

---

## 2. **Feature List – Prikaz obstoječih entitet**

**Namen implementacije:**  
Omogočiti upravitelju pregled vseh entitet v bazi na enoten in pregleden način.

**Način implementacije:**  
- V stranskem meniju aplikacije se nahaja sekcija **List**.
- Uporabnik lahko izbere eno od entitet: `Stops`, `Directions`, `Departures`, `Users`, `Lines`, `Routes`.
- Glede na izbiro se v osrednjem delu aplikacije prikaže dinamično generirana tabela z vsemi pripadajočimi podatki iz baze.

**Uporaba:**  
Upravitelj klikne na "List" v meniju, izbere želeno entiteto, in aplikacija prikaže vse obstoječe zapise te vrste iz baze.

---

## 3. **Feature Scraper – Uvoz podatkov**

**Namen implementacije:**  
Omogočiti avtomatiziran zajem podatkov s spletnega vira (Marprom) za polnjenje baze ali generiranje JSON datotek.

**Način implementacije:**  
- V stranskem meniju se nahaja možnost **Scraper**.
- Po kliku se ponudita dve funkciji:
  - **Scrape and save JSON file**: izvede scraping in shrani rezultat v `.json` datoteko.
  - **Scrape and import to database**: izvede scraping in rezultat takoj uvozi v bazo (prek `jsonImporter` funkcij).
- Uporaba temelji na lokalno definiranih scraping modulih v Kotlinu, brez zunanjih API-jev.

**Uporaba:**  
Upravitelj izbere "Scraper", nato klikne eno od možnosti za samodejno pridobivanje in shranjevanje podatkov.

---

## 4. **Feature Generate – Generiranje entitet**

**Namen implementacije:**  
Omogočiti hitro testiranje ali inicializacijo sistema z lažnimi (fake) podatki za različne entitete.

**Način implementacije:**  
- V stranskem meniju se nahaja sekcija **Generate**.
- Uporabnik izbere entiteto (npr. `User`, `Stop`, `Route`, `Direction`, `Departure`, `Line`).
- Glede na izbiro se prikaže ustrezen obrazec z možnostjo vnosa parametrov (npr. število entitet, intervali, lokacije itd.).
- Ob kliku na »Generiraj« se podatki tvorijo z uporabo faker funkcij in neposredno shranijo v bazo.

**Uporaba:**  
Uporabnik izbere "Generate", nastavi parametre za generiranje podatkov in klikne gumb, s čimer se vneseni podatki samodejno tvorijo in shranijo.

---
# Spletno programiranje

## 1. Feature: Sledenje lokaciji avtobusov v realnem času

**Namen implementacije**:  
Omogočiti uporabnikom vpogled v trenutno lokacijo avtobusov na poti, da lahko načrtujejo potovanja bolj učinkovito in zmanjšajo čas čakanja.

**Način implementacije**:  
Vzpostavljena WebSocket povezava s strežnikom (ws://40.68.198.73:8080/v1/estimate/simulate/), ki posreduje podatke o lokacijah avtobusov v realnem času. Vsak avtobus je prikazan kot interaktiven marker na zemljevidu z uporabo Mapbox GL JS knjižnice. Sistem uporablja [line_id] za identifikacijo poti.

**Uporaba**:  
Uporabniki izberejo želeno linijo, nakar se na zemljevidu prikažejo vsi aktivni avtobusi na tej liniji s posodobitvami položaja v realnem času.

## 2. Feature: Interaktivna mapa s postajami in linijami

**Namen implementacije**:  
Vizualizirati avtobusne poti in postaje za lažjo orientacijo in razumevanje omrežja javnega prevoza.

**Način implementacije**:  
Mapbox zemljevid z dodanimi podatkovnimi sloji za poti (polyline) in postaje (točke). Linije so različno obarvane za lažje razlikovanje. Podatki se pridobivajo preko API-ja (/v1/routes/ in /v1/routes/{line_id}/stations).

**Uporaba**:  
Uporabniki lahko izberejo linije v stranskem meniju, interaktivno raziskujejo postaje s klikom na markerje, ter dobijo dodatne informacije o voznih redih in linijah.

## 3. Feature: Zasedenost avtobusov skozi čas

**Namen implementacije**:  
Prikazati zgodovinske podatke o zasedenosti avtobusov za boljše načrtovanje potovanj in izogibanje gneči.

**Način implementacije**:  
Sistem uporablja barvno kodirane podatke o zasedenosti na zemljevidu in grafe, ki prikazujejo zasedenost po urah za izbrani datum. Implementiran je tudi časovni drsnik za animacijo podatkov skozi dan.

**Uporaba**:  
Uporabniki lahko izberejo datum in linijo ter vidijo, kdaj so avtobusi običajno najbolj zasedeni. Transportni načrtovalci lahko te podatke uporabljajo za optimizacijo kapacitet.

## 4. Feature: Analitika potnikov

**Namen implementacije**:  
Zagotoviti vpogled v vzorce potovanj potnikov za optimizacijo storitev in načrtovanje virov.

**Način implementacije**:  
[PassengerDensityGraph.tsx] prikazuje grafe gostote potnikov po urah za izbrane linije. Podatki se pridobivajo preko API-ja z uporabo [line_id] za identifikacijo linij.

**Uporaba**:  
Upravljavci lahko analizirajo vzorce uporabe po dnevih, urah in linijah za boljše načrtovanje voznih redov in alokacijo vozil.


## 5. Feature: Sistem za zamude

**Namen implementacije**:  
Spremljanje zamud v realnem času in omogočanje uporabnikom, da poročajo o zamudah.

**Način implementacije**:  
[DelaysController.tsx] omogoča uporabnikom z računom prijavo zamud na določenih postajah. Sistem uporablja [line_id] za pravilno identifikacijo linij in združuje podatke o zamudah za prikaz problematičnih območij na zemljevidu.

**Uporaba**:  
Uporabniki lahko vidijo, kje prihaja do zamud, ter sami prispevajo podatke o zamudah, kar izboljšuje natančnost in ažurnost informacij za vse uporabnike sistema.

---
# Sistemske administracije

## 1. Feature: Gostovanje na Azure strežniku

**Namen implementacije**:  
Omogočanje razpoložljivosti, skalabilnosti in zanesljivosti spletne aplikacije z uporabo infrastrukture Microsoft Azure. Zagotavljanje javne dostopnosti in enostavnega upravljanja.

**Način implementacije**:  
Vzpostavitev in konfiguracija virtualne naprave preko spletne storitve Azure. 

**Uporaba**:  
Kot administrator se lahko s pomočjo SSH prijavim na strežnik, nakar pa lahko upravljam s trenutno aktivnimi Docker "containerji", s požarnim zidom, podatkovno bazo itd.
Uporabniki lahko preko javnega naslova dostopajo do spletne aplikacije.   

## 2. Feature: Namestitev storitev v okolju Docker

**Namen implementacije**:  
Poenostavitev postavitve, zagotavljanja prenosljivosti in izolacije storitev in njihovih odvisnosti. Omogoča hitrejšo in bolj zanesljivo namestitev v različnih okoljih (razvoj, testiranje, produkcija), zmanjšuje konflikte med knjižnicami in zagotavlja konsistentno delovanje.

**Način implementacije**:  
Uporaba Dockerfile-ov za definicijo slik aplikacij, ki vključujejo kodo, sistemska orodja, knjižnice in odvisnosti. 
Slike se pošljejo na javni repozitorij na spletni storitvi Docker Hub.
Enotno in avtomatiziramo grajenje ter zaganjane slik s pomočjo Docker Compose, kjer se definirajo storitve in se lahko poljubno zaganjajo.

**Uporaba**:  
Kot administrator najprej zagotovim, da imam nameščene najnovejše slike željenih storitev. Za tem zaženem Docker Compose datoteko, kjer so definirana pravila, vrstni red ter način zaganjanja definiranih storitev.

## 3. Feature: Avtomatsko testiranje kode s pomočjo GitHub Actions

**Namen implementacije**:  
Zagotoviti neko kakovost kode, zgodnje odkrivanje napak in pospešitev razvojnega cikla. Avtomatizacija testiranja zmanjšuje tveganje za napake in omogoča razvijalcem, da se osredotočijo na pisanje nove kode.


**Način implementacije**:  
V repozitoriju je dodana konfiguracijska datoteka YAML, ki definira "workflow". Ta "workflow" določa sprožilce (npr. potisk kode, odprtje zahteve za združitev), korake za postavitev okolja, namestitev odvisnosti, izvajanje testov ter generiranje poročil. GitHub Actions nato samodejno zažene ta workflow na vnaprej določenih strežnikih ob vsakem sprožilcu.

**Uporaba**:  
Razvijalec postisne kodo v GitHub repozitorij. GitHub Actions samodejno zažene teste in obvesti razvijalce o rezultatih. V primeru neuspešnih testov lahko razvijalci hitro identificirajo in odpravijo napake. 

## 4. Feature: Sprotna integracija s pomočjo "Webhookov"

**Namen implementacije**:  
Omogočiti avtomatizirano komunikacijo med različnimi sistemi in sprožitev dejanj v realnem času ob določenih dogodkih. S tem se pospeši pretok informacij in avtomatizirajo delovni procesi, kar zmanjšuje potrebo po ročnem posredovanju in izboljšuje odzivnost sistem.

**Način implementacije**:  
GitHub actions omogoča konfiguracijo webhook URL-ja. Ko se določen zgodi določen dogodek, sistem pošlje HTTP POST zahtevo na konfiguriran webhook URL. Ta zahteva običajno vsebuje JSON telo s podrobnostmi o dogodku. Ciljni sistem, v našem primeru naš Azure strežnik, sprejme to zahtevo in na podlagi vsebine ustrezno reagira.

**Uporaba**:  
Webhook je definiran s pomočjo skripte, ki je zagnana in neskončno teče na našen strežniku. Ob ustreznem HTTP zahtevku sproži avtomatizacijsko skripto na strežniku, ki prenese najnovejšo slike določenih storitev in jih zažene s pomočjo Dockerja. Vse to se zgodi brez potrebe posega administratorja.