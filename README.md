# BoatOat Weekend LATAM

Campanha independente da BoatOat Brasil para conhecer as preferências dos fãs na América Latina. A participação na pesquisa é voluntária. Nenhum evento foi confirmado.

## Site

O site funciona em português, espanhol e inglês. O cartão de fã é gerado no aparelho em PNG de 1080 × 1920. A personalização não exige cadastro e não registra uma resposta no mapa.

O mapa representa respostas agrupadas por país ou território de residência. De uma a quatro respostas, a contagem aparece como intervalo. A seleção no mapa não envia dados.

## Publicação

Use GitHub Pages a partir da raiz da branch `root` (pasta `/(root)`). O site é estático e dispensa compilação. Configure a URL pública do aplicativo de contagens em `config.js`. Enquanto estiver vazia, o cartão funciona e a coleta permanece em preparação.

O serviço recebe uma consulta GET com `data=1` e retorna apenas o estado da pesquisa, o link de resposta e as contagens por região. Nenhum arquivo de respostas, link de edição ou credencial deve ir para o repositório.

## Créditos

A ilustração foi criada para a campanha BoatOat Weekend LATAM. A cartografia foi adaptada de [Natural Earth](https://www.naturalearthdata.com/) pelo [World Atlas](https://github.com/topojson/world-atlas) em escala 1:110 milhões.
