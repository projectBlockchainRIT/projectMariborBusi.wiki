# Uporabnik

## 1. Dostop do sistema

Sistem je dostopen prek spletnega vmesnika:

http://40.68.198.73:8080/v1/

## 2. Prijava
* Na vstopni strani klikni Prijava.
* Vnesi uporabniško ime in geslo.
* Če še nimaš računa, klikni Registracija in sledi postopku.
## 3. Uporaba funkcij

Po uspešni prijavi lahko:
* Brskaš po avtobusnih linijah.
* Preveriš povezave med postajališči.
* Uporabljaš napredne iskalne funkcije.

Če naletiš na težavo, kontaktiraj podporo ali razvijalce.

# Upravitelj

Ta navodila so namenjena upravitelju, ki skrbi za vzdrževanje baze podatkov in urejanje podatkov prek aplikacije Data Manager.

## 1. Kloniranje repozitorija

Najprej si prenesi (kloniraj) GitHub projekt:
```
git clone https://gitlab.com/projectBlockchainRIT/projectMariborBusi.git
cd projectMariborBusi
```

## 2. Zagon podatkovne baze (PostgreSQL) z Dockerjem

Premakni se v mapo spletnoProgramiranje, kjer se nahaja docker-compose.yml:
```
cd spletnoProgramiranje
```

Zaženi samo del z bazo podatkov:
```
docker-compose up -d db
```

Po zagonu bo PostgreSQL baza dostopna na vratih, definiranih v docker-compose.yml (privzeto 5432).

## 3. Nastavitev povezave v Data Manager aplikaciji

Vrni se nazaj iz mape spletnoProgramiranje:
```
cd ..
```

Premakni se v mapo z nastavitveno datoteko:
```
cd principiProgramskihJezikov/dataManagerApp/src/main/kotlin/db
```

Odpri datoteko DatabaseConnector.kt in posodobi povezavo z ustreznimi podatki:
```
val url = "jdbc:postgresql://localhost:5432/ime_baze"
val user = "postgres"
val password = "geslo"
```

Poskrbi, da se povezava ujema z nastavitvami v docker-compose.yml.

## 4. Zagon Data Manager aplikacije

Vrni se v glavno mapo aplikacije
```
cd ..
```

Zaženi aplikacijo z ukazom:
```
kotlinc -script ui/main.kt
```

Alternativno lahko uporabiš IDE (npr. IntelliJ IDEA), odpreš projekt in zaženeš main.kt.

## 5. Uporaba Data Manager aplikacije

Po zagonu se odpre namizna aplikacija, kjer lahko:

* Pregleduješ in urejaš podatke v bazi.
* Nalagaš podatke iz .json datotek.
* Izvažaš in shranjuješ spremembe.

# Navodila za razvijalca

Ta navodila so namenjena **razvijalcu**, ki želi zagnati celoten sistem lokalno za nadaljnji razvoj in testiranje.

---

## 1. Kloniranje repozitorija

Najprej kloniraj projekt iz GitHuba:

```
git clone https://gitlab.com/projectBlockchainRIT/projectMariborBusi.git
cd projectMariborBusi
```

## 2. Zagon backend strežnika in podatkovne baze

Premakni se v mapo spletnoProgramiranje, kjer se nahaja docker-compose.yml:
```
cd spletnoProgramiranje
```

Zaženi oba servisa — backend in PostgreSQL bazo:
```
docker-compose up -d
```

## 3. Polnjenje baze podatkov

Ko sta backend in baza zagnana, napolni bazo s podatki z uporabo skripte dataLoader.sh:

```
./dataLoader.sh
```
Skripta bo uvozila vse potrebne začetne podatke v bazo PostgreSQL.

## 4. Zagon uporabniškega vmesnika (frontend)

Premakni se v mapo dashboard, kjer se nahaja frontend aplikacija:
```
cd ../dashboard
```
Namesti vse potrebne odvisnosti:

```
npm install
```

Zaženi razvojni strežnik:

```
npm run dev
```
Aplikacija bo dostopna na http://localhost:5173 ali ustreznem portu.