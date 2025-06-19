# 1. Projektne specifikacije

## 1.1 Namen projekta

Projekt **M-busi** je prototip digitalnega dvojčka mestnega avtobusnega sistema v Mariboru, razvit kot del študijskega programa *Blockchain in digitalni dvojčki* na Fakulteti za elektrotehniko, računalništvo in informatiko. Namen projekta je razviti sistem, ki omogoča **vizualizacijo trenutnega stanja avtobusov** (lokacija, zamude, zasedenost) in **upravljanje prometnih entitet** preko grafičnih in administrativnih orodij.

### Skupine uporabnikov:
- **Potniki**: vpogled v zamude in zasedenost na interaktiven način.
- **Upravitelji** (npr. mestna občina ali prevozniki): dodajanje, urejanje in spremljanje avtobusnih linij, postajališč, voženj.
- **Razvijalci ali raziskovalci**: uporaba sistema za testiranje, simulacije ali nadgradnjo z dejanskimi senzorji/podatki v prihodnosti.

## 1.2 Opis rešitve

Rešitev vključuje:
- **Backend storitev** napisano v jeziku Go, ki izpostavlja REST API vmesnik (dokumentiran s Swaggerjem) in periodično pridobiva ter simulira podatke iz realnih voznih redov.
- **Frontend aplikacijo** v React + TypeScript, z uporabo **Mapbox GL** za prikaz simulirane lokacije avtobusov in podatkov o zasedenosti/zamudah.
- **Namizno aplikacijo** razvito v **Kotlin Compose**, ki omogoča upravljanje z bazo (scraping podatkov, ročno dodajanje, urejanje, brisanje).

### Kako rešitev naslavlja potrebe uporabnikov:
- Potnikom omogoča dostop do aktualnih informacij na uporabniku prijazen način.
- Upravitelji lahko vzdržujejo vozni red, linije in spremljajo dogajanje na postajah.
- Sistem omogoča razširitev v smeri realnega časovnega senzorja (npr. GPS, potniški števci).

## 1.3 Funkcionalne zahteve

### Ključne funkcionalnosti:
- Simulacija trenutne lokacije avtobusov na podlagi voznega reda.
- Prikaz zamud in zasedenosti avtobusov/postaj.
- Interaktivni zemljevid s postajami, linijami in avtobusi.
- Prijava uporabnika (email, geslo) in personaliziran pogled.
- Namizna aplikacija za scraping in administracijo entitet.
- Shranjevanje podatkov v relacijsko bazo PostgreSQL.

### Sistem zahteva naslednje entitete:
- **Line, Route, Direction, Stop** – za definicijo poti.
- **Departure, Time, Delay** – za definicijo voženj in zamud.
- **User** – za prijavo in personalizacijo.
- **Geo podatki** – za prikaz v MapBox.

### Sistemske zahteve

- Nameščena orodja:
  - **Docker** (različica ≥ 20.10)
  - **Docker Compose**

- Podprti operacijski sistemi:
  - Linux
  - macOS
  - Windows (prek WSL 2)

- Priporočeni sistemski viri:
  - **CPU**: vsaj 2 jedri
  - **RAM**: vsaj 4 GB
  - **Disk**: vsaj 500 MB prostega prostora
  - **Internetna povezava** (potrebna za scraping podatkov z marprom.si)

## 1.4 Tehnična struktura projekta

- Vse aplikacije so zagnane znotraj **Docker okolja** preko `docker-compose`
- **PostgreSQL** baza deluje znotraj izoliranega kontejnerskega omrežja
- Koda projekta je organizirana v naslednjo strukturo:



### Tehnična struktura projekta:
- Vse aplikacije so dockerizirane z uporabo `docker-compose`.
- Baza PostgreSQL teče znotraj mreže kontejnerjev.
- Projektna struktura:
  - `SpletnoProgramiranje/`
    - `backend/` (Go)
    - `dashboard/` (React)
  - `PrincipiProgramskihJezikov/`
    - `DataManagerApp/` (Kotlin Compose)

## 1.4 Slovar izrazov in kratic

| Pojem | Pomen |
|-------|-------|
| **Digitalni dvojček** | Digitalna reprezentacija fizičnega sistema (v tem primeru javni prevoz). |
| **Mapbox GL** | Knjižnica za prikaz zemljevidov z interaktivno podporo. |
| **Swagger** | Orodje za generiranje dokumentacije iz OpenAPI specifikacije. |
| **Scraper** | Programski modul, ki samodejno pridobi podatke iz spletne strani (v tem primeru marprom.si). |

---

## 2. Celostni opis sistema

Sistem je sestavljen iz treh medsebojno povezanih komponent:

- **Backend (Go)** – zagotavlja API in nadzor nad podatki.
- **Frontend (React)** – vizualizira stanje sistema.
- **Namizna aplikacija (Kotlin)** – omogoča urejanje baze in zajem podatkov.

Vsa komunikacija poteka preko REST API klicev, vse storitve pa so dostopne znotraj mreže Docker kontejnerjev.

## 3. Ključne funkcionalnosti

| Funkcionalnost | Opis |
|----------------|------|
| Zemljevid | Prikaz vseh linij, postaj in lokacije avtobusov. |
| Simulacija | Lokacije avtobusov se izračunajo glede na čase odhodov. |
| Zamude/zasedenost | Simulirani in ročno dodani podatki. |
| Upravljanje | Namizna aplikacija za vnos, urejanje in brisanje entitet. |
| Prijava | Uporabniki se registrirajo in prijavijo preko spletne storitve. |
| Podatkovna analitika | Prijavljeni uporabniki imajo možnost vpogleda v grafične prikaze podatkov iz baze. |

## 4. Zunanji vmesniki

| Vmesnik | Tip | Opis |
|---------|-----|------|
| REST API | HTTP/JSON | Komunikacija med frontend in backend. |
| Mapbox | JS SDK | Interaktivni prikaz podatkov na zemljevidu. |
| PostgreSQL | DB | Relacijska baza za shranjevanje podatkov. |

## 5. Ne-funkcionalne zahteve

- Vse storitve so dockerizirane.
- Sistem podpira razširljivost (dodajanje realnih senzorjev).
- Modularna koda omogoča nadaljnji razvoj.
- Backend ima avtomatsko generirano Swagger dokumentacijo.

## 6. Predpostavke in odvisnosti

- Sistem temelji na voznih redih s spletne strani Marprom.
- Za simulacijo lokacije ni uporabljen dejanski GPS.
- Zasedenost in zamude so simulirane, a sistem omogoča ročni vnos (ali v prihodnje integracijo s senzorji).
- Uporabniški sistem ne ločuje vlog (ni posebnega admina).

---
