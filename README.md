# radar enchant

<img src="img/logo.svg" align="right" alt="logo do radar enchant" width="120" height="120">

O radar enchant é um globo 3D que mostra o tráfego chegando a um servidor real, **ao vivo**. Cada acesso HTTP vira um arco azul e cada tentativa de login por SSH vira um arco vermelho, do país de origem até o servidor.

- **Ao vivo:** eventos novos a cada 5 segundos e totais a cada 20.
- **Por país e continente:** placar SSH × HTTP, ritmo por minuto, ranking e linha do tempo de 1 hora a 7 dias.
- **Anônimo:** a API devolve só dados agregados, com coordenadas arredondadas. Nunca sai IP, usuário ou caminho acessado.
- **Leve:** site estático no nginx, em um contêiner limitado a 64 MB, e API em Python só com a biblioteca padrão.

<p align="center">
  <a href="https://radarenchant.infinitymais.com.br"><img src="docs/radar.webp" alt="Globo do radar enchant com os arcos de tráfego e os painéis de países e eventos" width="820"></a>
</p>

<p align="center">
  <a href="https://radarenchant.infinitymais.com.br"><b>ver no ar</b></a> · <a href="https://vhbrilhante.github.io/portifolio/">portfólio</a>
</p>

---

**projeto em equipe**, da disciplina DevOps e Computação em Nuvem · Loki, Docker, nginx, Apache, Python

Cassio Bona Eulalio, Pedro Henrique Carpina Farias Alves, João Vitor Ferreira Ribeiro, Marcelo Henrique Maciel da Silva e Victor Hugo Brilhante Bezerra.

---

## Como funciona

```mermaid
flowchart LR
    V(["visitantes e bots"]) -->|"HTTP e SSH"| S["servidor"]
    S -->|"logs com GeoIP"| L[("Loki")]
    N(["navegador"]) --> A["Apache"]
    A -->|"/"| W["nginx no Docker<br/>127.0.0.1:8091"]
    A -->|"/api/"| P["API em Python<br/>127.0.0.1:9300"]
    P -->|"consulta"| L
```

1. O servidor registra os acessos do Apache e as tentativas de SSH. Um coletor, que fica fora deste repositório, acrescenta país, cidade e coordenadas (GeoIP) e envia tudo ao **Loki**.
2. A **API** (`api/app.py`) consulta o Loki, soma os eventos e tira o que identifica alguém. As respostas ficam 15 segundos em cache.
3. O **site** busca a API e desenha os arcos com o globe.gl. As chamadas da própria página não contam como tráfego.
4. O **Apache** recebe tudo no mesmo domínio: `/` vai para o site e `/api/` vai para a API.

## Uso

<details><summary><b>Rodar na sua máquina ou servidor</b></summary>

1. Suba o site, em `127.0.0.1:8091`:

    ```sh
    docker compose up -d --build
    ```

2. Suba a API, em `127.0.0.1:9300`, apontando para o seu Loki:

    ```sh
    LOKI_URL=http://127.0.0.1:3100 python3 api/app.py
    ```

3. Publique com o vhost `apache-radarenchant.conf`, trocando o domínio pelo seu:

    ```sh
    certbot --apache -d radarenchant.infinitymais.com.br --redirect
    ```

O Loki precisa receber os logs com as labels `job`, `result`, `geoip_*` e `status_class`.

</details>

<details><summary><b>Estrutura das pastas</b></summary>

```
index.html, main.js, css/, img/   site
js/vendor/, data/                 globe.gl, topojson-client e o mapa-múndi
Dockerfile, nginx.conf            imagem nginx do site
docker-compose.yml                sobe o site em 127.0.0.1:8091
api/                              API do mapa em 127.0.0.1:9300
apache-radarenchant.conf          vhost: / para o site, /api/ para a API
```

</details>

## Configuração

A API é configurada por variáveis de ambiente:

- **`LOKI_URL`**: endereço do Loki.
- **`LISTEN`**: endereço e porta da API.
- **`SERVER_NAME`** e **`SERVER_CITY`**: nome e cidade do servidor, mostrados na página.
- **`SERVER_LAT`** e **`SERVER_LON`**: ponto do globo onde os arcos chegam.

## API

| Rota | O que devolve |
| --- | --- |
| `GET /api/trafego?range=1h\|6h\|24h\|7d` | totais, países, cidades, continentes e série temporal |
| `GET /api/eventos?limit=60` | últimos eventos dos 30 minutos anteriores (até 300): tipo, país, cidade e status HTTP |
| `GET /api/saude` | se a API está de pé |

## Créditos

[globe.gl](https://github.com/vasturiano/globe.gl) (MIT), [topojson-client](https://github.com/topojson/topojson-client) e [world-atlas](https://github.com/topojson/world-atlas) (ISC). IP Geolocation by [DB-IP](https://db-ip.com) (CC BY 4.0).
