# radar enchant

Globo 3D com o tráfego chegando ao servidor **ao vivo**: acessos HTTP em azul, tentativas de SSH em vermelho.

**projeto em equipe** · Loki, Docker, nginx, Apache, Python · [ver no ar](https://radarenchant.infinitymais.com.br) · [portfólio](https://vhbrilhante.github.io/portifolio/)

## O que mostra

- Placar SSH × HTTP, ritmo por minuto, ranking de países, continentes, feed das últimas chegadas e linha do tempo
- Arcos animados de cada evento até o servidor, países coloridos pela intensidade, tema claro/escuro
- Dados agregados e anônimos (sem IP, usuário ou caminho)

## Estrutura

```
index.html, main.js, css/, img/   site
js/vendor/, data/                 globe.gl, topojson-client e o mapa-múndi (world-atlas)
Dockerfile, nginx.conf            imagem nginx do site
docker-compose.yml                sobe o site em 127.0.0.1:8091
api/                              API do mapa (Python, só biblioteca padrão) em 127.0.0.1:9300
apache-radarenchant.conf          vhost do Apache: / -> site, /api/ -> API
```

## De onde vêm os dados

A API (`api/app.py`) consulta um **Loki** com os logs de acesso do Apache e as tentativas de SSH já
enriquecidos com GeoIP (labels `job`, `result`, `geoip_*`, `status_class`) e devolve só agregados:

- `GET /api/trafego?range=1h|6h|24h|7d`: totais, países, cidades, continentes e série temporal
- `GET /api/eventos?limit=60`: últimos eventos (tipo, país, cidade, status HTTP)

## Rodar

```bash
docker compose up -d --build                         # site em 127.0.0.1:8091
LOKI_URL=http://127.0.0.1:3100 python3 api/app.py    # API em 127.0.0.1:9300
```

Depois, publique com o vhost `apache-radarenchant.conf` e `certbot --apache -d radarenchant.infinitymais.com.br --redirect`.

## Créditos

[globe.gl](https://github.com/vasturiano/globe.gl) (MIT), [topojson-client](https://github.com/topojson/topojson-client)
e [world-atlas](https://github.com/topojson/world-atlas) (ISC). IP Geolocation by [DB-IP](https://db-ip.com) (CC BY 4.0).
