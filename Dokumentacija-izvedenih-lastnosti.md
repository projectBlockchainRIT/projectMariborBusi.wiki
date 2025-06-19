# Prevajanje programskih jezikov

## 1. Feature: Domensko specifični jezik

**Namen implementacije**:  
Omogočiti razvijalcem s pomočjo domensko specifičnega jezika risati linije in različne ostale entite potrebne za risanje mesta in avtobusnih linij

**Način implementacije**:  

   * Leksikalni analizator: Razvit analizator, ki vhodni besedilni opis infrastrukture pretvori v tokene.

   * Skladenjski (sintaktični) analizator: Na osnovi tokenov gradi abstraktno sintaktično drevo (AST) glede na definirano slovnico jezika.

   * AST struktura: Oblikovana podatkovna struktura za reprezentacijo različnih elementov infrastrukture (ceste, zgradbe, avtobusne postaje, linije...).

   * ASTtoGeoJsonConverter: Implementiran pretvornik, ki AST pretvori v GeoJSON format za nadaljnjo vizualizacijo ali prostorske analize.

   * Prostorske funkcije:

        * Preverjanje ali se avtobusna postaja dotika določene avtobusne linije.

        * Iskanje najbližje avtobusne postaje glede na določeno točko.

        * Poizvedba vseh avtobusnih postaj znotraj določenega radija od dane koordinate.

**Uporaba**:  
Razvijalec napiše kodo s katero lahko na zemljevidu nariše različne entitete.

---
# Principi programskih jezikov

## 1. Feature: Dodajanje novih postajališč prek DataManager aplikacije

**Namen implementacije**:  
Omogočiti upravitelju dodajanje novih avtobusnih postajališč prek grafičnega vmesnika.

**Način implementacije**:  
- DataManager aplikacija (desktop UI) uporablja Kotlin + Compose.
- V datoteki `StationForm.kt` smo dodali obrazec za vnos imena, ID in koordinate postaje.
- Ob kliku na gumb "Dodaj" se podatki serializirajo in pošljejo na backend API (`POST /api/stations`), ki jih shrani v bazo.

**Uporaba**:  
Upravitelj zažene aplikacijo, izpolni obrazec za novo postajo in klikne »Dodaj«.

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

## 1. Feature: <Adrian = dummy>

**Namen implementacije**:  
...

**Način implementacije**:  
...

**Uporaba**:  
...

