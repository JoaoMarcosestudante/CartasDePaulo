# Cartas de Paulo em Atos

Um mapa cronológico interativo que mostra em que momento do livro de Atos cada uma das 13 cartas de Paulo foi escrita: de onde, para quem, em que ano aproximado e com quais companheiros.

A página é um único arquivo HTML, sem dependências nem etapa de build.

## O que a página mostra

- **Atos 1–28 de relance:** uma faixa com os 28 capítulos de Atos, coloridos por fase (igreja em Jerusalém, conversão, 1ª, 2ª e 3ª viagens, concílio, prisão e Roma), com cada carta marcada no capítulo em que foi escrita.
- **Mapa das viagens:** as rotas da 1ª, 2ª e 3ª viagens missionárias e da viagem a Roma sobre o contorno real do Mediterrâneo oriental, com os nomes das regiões romanas (Macedônia, Acaia, Ásia, Galácia, Judeia…).
  - Zoom com a roda do mouse, gesto de pinça, botões **+** / **−** ou duplo clique; arraste para mover.
  - Ao escolher uma viagem, o mapa se enquadra na região dela e mostra só as cidades do percurso.
  - Os nomes mantêm o tamanho na tela durante o zoom; nomes sobrepostos ficam ocultos até haver espaço.
- **Linha do tempo:** cada trecho de Atos ao lado das cartas escritas nele, com local, data, destinatários, contexto e os companheiros de Paulo naquela fase (com referência bíblica).
- **Tabela final:** as 13 cartas em ordem cronológica.
- Tema claro e escuro automático, de acordo com o sistema.

## Resumo da cronologia

| # | Carta | Trecho de Atos | Local | Data aprox. |
|---|---|---|---|---|
| 1 | Gálatas (hipótese do sul da Galácia) | Depois de At 14 | Antioquia da Síria | 48–49 d.C. |
| 2 | 1 Tessalonicenses | At 18:1-11 | Corinto | 50–51 d.C. |
| 3 | 2 Tessalonicenses | At 18:1-11 | Corinto | 51 d.C. |
| 4 | 1 Coríntios | At 19 | Éfeso | 54–55 d.C. |
| 5 | 2 Coríntios | At 20:1-2 | Macedônia | 55–56 d.C. |
| 6 | Romanos | At 20:2-3 | Corinto | 56–57 d.C. |
| 7 | Colossenses | At 28:30-31 | Roma | 60–62 d.C. |
| 8 | Filemom | At 28:30-31 | Roma | 60–62 d.C. |
| 9 | Efésios | At 28:30-31 | Roma | 60–62 d.C. |
| 10 | Filipenses | At 28:30-31 | Roma (debatido) | 61–62 d.C. |
| 11 | 1 Timóteo | Depois de Atos | Macedônia (?) | 62–64 d.C. |
| 12 | Tito | Depois de Atos | Incerto | 62–64 d.C. |
| 13 | 2 Timóteo | Depois de Atos | Roma | 64–67 d.C. |

### Sobre as datas

Atos não menciona nenhuma carta de Paulo. A posição de cada carta vem de pistas dentro dela (cidades, companheiros, a oferta para Jerusalém, as prisões). As datas seguem uma cronologia tradicional, ancorada em dois pontos que podem ser verificados fora da Bíblia: o proconsulado de Gálio em Corinto (At 18:12, c. 51–52 d.C.) e a troca dos governadores Félix e Festo (At 24:27).

Há debate entre estudiosos, e a página marca esses casos com borda tracejada:

- **Gálatas:** pode ter sido escrita durante a 3ª viagem (c. 53–56 d.C.), se os destinatários forem do norte da Galácia.
- **Filipenses:** além de Roma, há quem proponha Cesareia ou Éfeso.
- **Cartas pastorais** (1 e 2 Timóteo, Tito): autoria e data são discutidas.

Hebreus não entra na lista porque o texto não diz quem o escreveu.

## Estrutura

```
.
├── index.html   # a página completa (HTML, CSS e JavaScript juntos)
├── LICENSE      # licença MIT
└── README.md
```

O contorno de terra do mapa está embutido no próprio HTML como um caminho SVG, então a página não carrega nenhuma imagem externa. A única coisa vinda de fora são as fontes (Inter e Newsreader, do Google Fonts); sem internet, a página usa fontes do sistema.

## Como abrir localmente

Basta abrir o arquivo no navegador. Para servir por HTTP:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Publicar no Vercel

1. Suba a pasta para um repositório no GitHub.
2. No Vercel, clique em **Add New → Project** e importe o repositório.
3. Em **Framework Preset**, escolha **Other**. Deixe o Build Command e o Output Directory vazios.
4. Clique em **Deploy**.

Como o arquivo se chama `index.html`, a página abre direto na raiz do site (`https://seu-projeto.vercel.app/`). Cada novo push na branch principal publica uma nova versão automaticamente.

## Licença

O código deste projeto está sob a [licença MIT](LICENSE). O contorno do mapa (Natural Earth) e as fontes mantêm as licenças originais, listadas abaixo.

## Créditos

- Contorno de costas: [Natural Earth](https://www.naturalearthdata.com/), 1:50m Land, domínio público. Recortado para a região do Mediterrâneo oriental.
- Fontes: [Inter](https://fonts.google.com/specimen/Inter) e [Newsreader](https://fonts.google.com/specimen/Newsreader), via Google Fonts (SIL Open Font License).
- As referências bíblicas seguem a numeração usual das traduções em português.
