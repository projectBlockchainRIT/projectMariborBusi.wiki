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

## 1. Feature: <nekaj>

**Namen implementacije**:  
...

**Način implementacije**:  
...

**Uporaba**:  
...

---
# Sistemske administracije

## 1. Feature: <Adrian = dummy>

**Namen implementacije**:  
...

**Način implementacije**:  
...

**Uporaba**:  
...

