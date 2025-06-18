📘 Navodila za uporabo sistema MariborBusi

Dobrodošli v sistem MariborBusi, ki omogoča dostop do avtobusnih povezav mesta Maribor. Spodnja navodila so razdeljena po vlogah:

    [👤 Uporabnik](https://github.com/projectBlockchainRIT/projectMariborBusi/wiki/Navodila-za-namestitev-in-prijavo/_edit#-uporabnik)

    [💻 Razvijalec](https://github.com/projectBlockchainRIT/projectMariborBusi/wiki/Navodila-za-namestitev-in-prijavo/_edit#-razvijalec)

    [🛠️ Upravitelj](https://github.com/projectBlockchainRIT/projectMariborBusi/wiki/Navodila-za-namestitev-in-prijavo/_edit#-upravitelj)

👤 Uporabnik
1. Dostop do sistema

Sistem je dostopen prek spletnega vmesnika:

🔗 https://<vaš-url-do-dashboarda>
2. Prijava

    Na vstopni strani klikni Prijava.

    Vnesi uporabniško ime in geslo.

    Če še nimaš računa, klikni Registracija in sledi postopku.

3. Uporaba funkcij

Po uspešni prijavi lahko:

    Brskaš po avtobusnih linijah.

    Preveriš povezave med postajališči.

    Uporabljaš napredne iskalne funkcije.

    📌 Če naletiš na težavo, kontaktiraj podporo ali razvijalce.

💻 Razvijalec
1. Kloniranje projekta

git clone https://gitlab.com/projectBlockchainRIT/projectMariborBusi.git
cd projectMariborBusi/spletnoProgramiranje

2. Zagon z Dockerjem (backend + PostgreSQL baza)
a) Zaženi Docker:

docker-compose up -d

To zažene:

    Node.js/Express backend

    PostgreSQL podatkovno bazo

b) Napolni bazo s podatki:

chmod +x dataLoader.sh
./dataLoader.sh

3. Zagon frontenda (React dashboard)

cd dashboard
npm install
npm run dev

Frontend se bo zagnal na: http://localhost:5173
🛠️ Upravitelj
1. Spremljanje sistema

    Docker containere lahko preveriš z:

docker ps

Loge backend strežnika:

docker logs <ime_backend_containerja>

Stanje baze:

    Prijava v PostgreSQL:

        docker exec -it <postgres_container> psql -U postgres

2. Vnovični zagon storitev

Če pride do sprememb ali napake:

docker-compose down
docker-compose up -d

3. Posodabljanje kode

    Redno pull-aj spremembe iz GitLaba:

    git pull origin main

    Če je sprememba v backendu:

        Po potrebi ponovno zgradi Docker image ali restarta container.

📬 Kontakt in podpora

    Težave z uporabo: kontaktiraj razvijalce.

    Napake v podatkih: kontaktiraj upravitelja sistema.

    GitLab Issues: odpri zavihek "Issues" v repozitoriju.