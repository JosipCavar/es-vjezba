# Elasticsearch Vježba — Full-text search i agregacije

Vježba iz kolegija gdje sam kroz konkretan primjer (katalog knjiga i filmova) prošao cijeli životni ciklus rada s Elasticsearchom: pokretanje klastera, definiranje mappinga, unos podataka, full-text pretraga i agregacije.

---

## Tehnologije

- **Elasticsearch 8.12.0**
- **Kibana 8.12.0**
- **Docker Compose**

---

## Kako pokrenuti okruženje

### Preduvjeti

- Instaliran [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- Docker Desktop mora biti pokrenut prije pokretanja naredbi

### Pokretanje

```bash
# Klonirati repozitorij
git clone <link-na-repozitorij>
cd es-vjezba

# Pokrenuti Elasticsearch i Kibanu
docker compose up -d

# Provjera da su kontejneri pokrenuti
docker compose ps
```

### Provjera da Elasticsearch radi

```bash
curl http://localhost:9200
curl http://localhost:9200/_cat/health?v
```

### Kibana

Kibana je dostupna na: [http://localhost:5601](http://localhost:5601)

Za pisanje upita: **☰ → Management → Dev Tools**

### Zaustavljanje okruženja

```bash
docker compose down
```

---

## Struktura repozitorija

```
es-vjezba/
├── docker-compose.yml   # Konfiguracija Elasticsearch i Kibana kontejnera
├── queries.http         # Svi upiti iz vježbe s komentarima
├── README.md            # Opis projekta i upute za pokretanje
├── ODGOVORI.md          # Pisani odgovori na pitanja iz zadataka
└── screenshots/         # Screenshotovi rezultata iz Kibana Dev Tools

```

---

## Što se nalazi u vježbi

### Indeks `knjige`
- 5 knjiga klasične književnosti (Andrić, Selimović, Dostojevski)
- Custom `hrvatski_analyzer` s lowercase i asciifolding filterima
- Multi-field mapping (text + keyword) za polje naslov

### Indeks `filmovi`
- 8 filmova različitih žanrova (sci-fi, drama, akcija)
- Ista struktura analyzera kao kod knjiga
- Polje `ocjena` umjesto `cijena`

### Upiti koji su rađeni
- **match** — full-text pretraga po opisu i naslovu
- **term** — točna pretraga po autoru/redatelju
- **range** — filtriranje po godini, cijeni, ocjeni
- **bool** — kombinacija must, filter, range
- **_analyze** — debug tokenizacije teksta
- **agregacije** — terms, avg, max po žanru, autoru i dostupnosti