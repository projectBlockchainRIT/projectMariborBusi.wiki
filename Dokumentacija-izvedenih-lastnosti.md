# 📄 Dokumentacija izvedenih lastnosti

## ✅ Issue #1: Prikaz voznih linij na zemljevidu

**Namen implementacije**:  
Omogočiti uporabniku vizualen pregled vseh avtobusnih linij v mestu Maribor, prikazanih na zemljevidu.

**Način implementacije**:  
- Uporabili smo knjižnico Leaflet.js za prikaz zemljevida v frontend React aplikaciji (`dashboard/MapView.tsx`).
- Podatke o linijah pridobimo z `GET` klicem na backend endpoint `/api/lines`, ki jih backend posreduje iz PostgreSQL baze.
- Vsaka linija je prikazana kot `Polyline` komponenta z označenimi postajališči.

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

