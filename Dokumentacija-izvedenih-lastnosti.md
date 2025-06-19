## Issue #1: Domensko specifični jezik

**Namen implementacije**:  
Omogočiti razvijalcem s pomočjo domensko specifičnega jezika risati linije in različne ostale entite potrebne za risanje mesta in avtobusnih linij

**Način implementacije**:  

   * Leksikalni analizator: Razvit analizator, ki vhodni besedilni opis infrastrukture pretvori v tokene.

   * Skladenjski (sintaktični) analizator: Na osnovi tokenov gradi abstraktno sintaktično drevo (AST) glede na definirano slovnico jezika.

   * AST struktura: Oblikovana podatkovna struktura za reprezentacijo različnih elementov infrastrukture (ceste, zgradbe, avtobusne postaje, linije...).

   * ASTtoGeoJsonConverter: Implementiran pretvornik, ki AST pretvori v GeoJSON format za nadaljnjo vizualizacijo ali prostorske analize.

   * Prostorske funkcije:

        Preverjanje ali se avtobusna postaja dotika določene avtobusne linije.

        Iskanje najbližje avtobusne postaje glede na določeno točko.

        Poizvedba vseh avtobusnih postaj znotraj določenega radija od dane koordinate.

Ta epik zajema temeljne funkcionalnosti za razumevanje in interpretacijo infrastrukturnega jezika ter omogoča prostorsko analitiko nad opisanimi podatki.

**Uporaba**:  
Uporabnik odpre dashboard, kjer se avtomatsko naložijo vse linije in prikažejo na interaktivnem zemljevidu.

---

## ✅ Issue #2: Dodajanje novih postajališč prek DataManager aplikacije

**Namen implementacije**:  
Omogočiti upravitelju dodajanje novih avtobusnih postajališč prek grafičnega vmesnika.

**Način implementacije**:  
- DataManager aplikacija (desktop UI) uporablja Kotlin + Compose.
- V datoteki `StationForm.kt` smo dodali obrazec za vnos imena, ID in koordinate postaje.
- Ob kliku na gumb "Dodaj" se podatki serializirajo in pošljejo na backend API (`POST /api/stations`), ki jih shrani v bazo.

**Uporaba**:  
Upravitelj zažene aplikacijo, izpolni obrazec za novo postajo in klikne »Dodaj«.

---

## ✅ Issue #3: Avtentikacija uporabnika

**Namen implementacije**:  
Zavarovati dostop do administrativnih funkcionalnosti in personalizirati uporabniško izkušnjo.

**Način implementacije**:  
- Backend uporablja JWT (JSON Web Tokens) za preverjanje identitete uporabnikov.
- Uporabnik se prijavi z obrazcem (`Login.tsx`), kjer se podatki pošljejo na `/api/auth/login`.
- Backend vrne JWT, ki se shrani v localStorage in uporablja za avtentikacijo nadaljnjih klicev.

**Uporaba**:  
Uporabnik vnese e-pošto in geslo, prejme žeton in ima dostop do zaščitenih funkcij.

---

## ✅ Issue #4: Nalaganje začetnih podatkov v bazo

**Namen implementacije**:  
Zagotoviti začetne podatke za testiranje in uporabo sistema brez ročnega vnosa.

**Način implementacije**:  
- Bash skripta `dataLoader.sh` v mapi `spletnoProgramiranje/` izvede SQL ukaze in API klice za polnjenje baze.
- Podatki vključujejo postajališča, linije in razporede, definirane v `json/` in `sql/` datotekah.
- Skripta se zažene po vzpostavitvi baze prek Dockerja.

**Uporaba**:  
Po zagonu `docker-compose up`, se zažene `./dataLoader.sh` za inicializacijo podatkov.

---

## ✅ Issue #5: Prikaz prihodov avtobusov na postajo

**Namen implementacije**:  
Uporabniku prikazati realnočasovni ali simulirani prihod avtobusa na izbrano postajo.

**Način implementacije**:  
- Backend omogoča pridobivanje prihajajočih voženj preko `/api/arrivals?station_id=ID`.
- Frontend uporablja `useEffect` hook za osveževanje podatkov vsakih 30 sekund.
- Vmesnik prikazuje ime linije, predvideni čas prihoda in cilj.

**Uporaba**:  
Uporabnik klikne postajo na zemljevidu in dobi seznam prihodov v realnem času.

---

