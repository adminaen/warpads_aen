---
name: "busca-ads-escalados"
description: "Buscar anúncios ativos e escalados de concorrentes na Biblioteca de Anúncios da Meta, transcrever os vídeos e separar ganchos e fórmulas para modelar novos ads do AEN."
---

# Busca de ads escalados do nicho

Use quando pedirem para pesquisar anúncios de concorrentes, ads escalados, referências ou inspiração na Meta, ou para renovar o acervo de criativos a partir do mercado.

**Diário visual.** Se a linha "Diário visual" no topo de `claude/esteira-ads.md` disser `ligado`, escrever cada passo da busca (com uma amostra de mini-prints dos frames dos ads achados) no Google Doc "Esteira de ads AEN ao vivo", seguindo a seção "Diário visual no Google Doc" da skill `esteira-ads-aen`, mesmo quando a busca for chamada fora da rodada.

Princípio decidido pela Tamyres: a modelagem usa **só os anúncios do mercado**. Não misturar métricas históricas do AEN nessa etapa. A intenção é trazer algo novo com base no que está escalado agora.

## Palco ao vivo

A página "Palco da esteira de ads" (slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`) mostra este trabalho em tempo real. Escrever nela a cada pequeno passo, do jeito descrito na seção "Painel ao vivo" da skill `esteira-ads-aen` (`mcp__claude-artifacts__db_write`, uma escrita por vez): `merge` do `passo` em `rodada/atual` e um documento novo em `eventos/<AAAAMMDD-HHMMSS>` com `ts`, `skill`, `ad`, `msg`, `tipo`, `rodada`, `acao` e `dados`. Quando a skill for chamada fora de uma rodada da esteira, abrir `rodada/atual` no início (`estado: "rodando"`) e fechar no fim (`estado: "ociosa"`, `fim`, `resumo`).

Gravar o conteúdo real e inteiro em `dados`; o palco encena aos poucos. Nada de token, chave, link assinado ou dado pessoal de aluno. Se uma escrita falhar, seguir o trabalho e avisar no fim: o palco nunca segura a busca.

| acao | dados | quando |
|---|---|---|
| `busca.consultas` | `pais`, `consultas: [texto]` | ao disparar a varredura do passo 1 |
| `busca.ads` | `ads: [{anunciante, gancho, dias, copias, formato}]` | ao ler o dataset: todos os ads, inclusive os de fora do nicho |
| `busca.descarte` | `anunciantes: [nome]`, `motivo` | ao descartar quem está fora do nicho |
| `busca.anunciantes` | `anunciantes: [{nome, ativos, sinal}]`, com `sinal` em `forte`, `médio` ou `fraco` | ao montar a tabela de sinal de escala |
| `busca.transcricao` | `itens: [{anunciante, gancho}]`, com a fala transcrita já limpa | a cada leva de transcrições que chega no passo 2 |
| `busca.modelo` | `anunciante`, `formula`, `gancho`, `porque` | ao escolher cada grupo a modelar; `tipo: move` |

Em `busca.ads`, `gancho` é a primeira frase da legenda ou da fala, com até 120 caracteres; `dias` é o tempo no ar e `copias` o `collationCount`. Mandar no máximo 40 ads por evento, em eventos seguidos.

## Ferramentas

Apify (carregar com ToolSearch: `mcp__Apify__call-actor`, `get-actor-run`, `get-dataset-items`, `abort-actor-run`, `fetch-actor-details`).

| Etapa | Actor | Para quê |
|---|---|---|
| 1. Varredura por palavra-chave | `automation-lab/facebook-ads-library` | Barato e rápido. Acha quem anuncia no nicho |
| 2. Portfólio por anunciante + transcrição | `memo23/facebook-ads-library-scraper-ppe` | Puxa todos os ativos de cada anunciante e transcreve os vídeos (`transcribeVideos: true`) |

## Passo 1: varredura do nicho

```json
{
  "searchQueries": ["recolocação profissional", "currículo LinkedIn", "transição de carreira", "vagas de emprego mentoria", "workshop online gratuito", "consultoria agende diagnóstico"],
  "country": "BR", "activeStatus": "active", "mediaType": "all",
  "sortBy": "impressions", "maxAds": 30
}
```
- Para México ou Espanha, trocar `country` (MX, ES) e escrever as buscas no idioma.
- Rodar com `waitSecs: 45` e acompanhar com `get-actor-run`. Leva cerca de 3 minutos.
- Ler com `get-dataset-items` usando `fields=pageName,pageId,startDate,displayFormat,collationCount,title,ctaText,bodyText,adLibraryUrl`. Muito resultado vem de fora do nicho (bancos, faculdades, lojas): descartar.
- Guardar o `pageId` de cada anunciante do nicho.

## Passo 2: portfólio dos anunciantes com transcrição

```json
{
  "advertisers": ["<pageId>", "..."],
  "searchCountries": ["BR"], "activeStatus": "active",
  "resultsLimit": 40, "transcribeVideos": true
}
```
- Passar `callOptions.maxTotalChargeUsd` (ex.: 10) e `waitSecs: 0`.
- **É lento**: cerca de 10 anúncios a cada 2 ou 3 minutos por causa da transcrição. Avise a Tamyres que leva de 20 a 30 minutos.
- O actor percorre a primeira página de todos os anunciantes antes de ir para a segunda. Quando todos os anunciantes tiverem aparecido no dataset, dá para abortar (`abort-actor-run`, `gracefully: true`) e trabalhar com o que veio. Diga que a contagem de ativos é um piso.
- Esperar com `sleep` no Bash entre consultas, em vez de consultar sem parar.
- Campos úteis: `pageName,adArchiveID,startDateFormatted,collationCount,snapshot.displayFormat,snapshot.title,snapshot.ctaText,snapshot.body.text,hookSpoken,transcript`.
- A saída passa do limite e é salva em arquivo. Processar com Python: juntar os arquivos, agrupar por anunciante, ordenar por data e marcar textos duplicados, gerando um resumo legível (`ads.txt`) para ler por partes.

## Armadilhas já vistas
- O gancho de anúncio em vídeo quase sempre está na **fala**, não na legenda. Sem transcrição, a análise fica rasa.
- A transcrição é automática e cheia de erros ("linkedinho", "cyber mais" = saiba mais). Ao citar, limpar o texto e avisar para conferir no áudio.
- Anúncios dinâmicos (DCO) às vezes vêm com `{{product.name}}` no texto. Nesses, vale só a transcrição.
- Vídeo só com música gera transcrição lixo (ex.: letra em inglês). Ignorar.
- Muitos anúncios repetem a mesma legenda com vídeos diferentes: o que muda é a fala. Não descartar como duplicado só pela legenda.

## Como julgar "escalado"
A Biblioteca não mostra resultado no Brasil. Use os sinais:
1. **Ritmo de criativo novo**: muitos anúncios novos nas últimas semanas (ex.: 14 vídeos novos em duas semanas).
2. **Tempo no ar**: o mesmo anúncio rodando há meses.
3. **Cópias**: `collationCount` alto ou a mesma copy em vários anúncios.
4. **Teste em série**: o mesmo formato com ganchos diferentes (sinal de que estão testando para escalar).

Monte uma tabela por anunciante: ativos coletados, ritmo, leitura. Anunciantes com sinal fraco não ganham grupo, mas os bons ganchos deles vão para o banco.

## O que entregar

Salvar no projeto "Criação de ads" com `project_write`:

1. **`claude/referencias-ads-mercado-AAAA-MM-DD.md`**: quem está escalando, com link da Biblioteca de cada anúncio.
2. **`claude/modelagem-ads-mercado-AAAA-MM-DD.md`** com:
   - Tabela de sinal de escala.
   - Padrões que se repetem entre os escalados (ex.: imperativo contra a intuição, "se eu estivesse procurando emprego...", lista numerada, desafio, autoridade de bastidor, mecanismo com nome, objeções em diálogo, casos com nome, ancoragem da aula, escassez da aula, demonstração na tela, chamada por perfil).
   - **Banco de ganchos**: original do concorrente → versão AEN, separados por anunciante.
   - **Arquitetura da remessa com um grupo por anunciante que chama atenção**: em cada grupo, um corpo modelado na fórmula daquele anunciante e de 1 a 4 ganchos por cima. Dentro do grupo só o gancho varia (par casado); entre grupos compara-se a fórmula. Cada gancho é um anúncio próprio.
   - Checagens: dor x desejo, conflito de metáfora, mecanismo.

Na resposta, resumir quem está escalando, mostrar alguns ganchos e perguntar o que falta para escrever.

## Adaptação dos ganchos (regras fixas do AEN)
Aplicar as regras da skill `escritor-de-anuncios-aen` em toda versão AEN:
- A primeira frase falada segmenta (emprego, currículo, LinkedIn, vaga), em cada gancho.
- Mecanismo é "inteligência artificial"; "robô" só como vilão.
- Nada de "sniper" ou "soldado" no anúncio: são termos do webinário. Explique o erro e o jeito certo com palavras do dia a dia.
- Para modelar um anúncio específico (ID da Biblioteca), siga a seção "Modelar um anúncio específico de concorrente" da skill `escritor-de-anuncios-aen`: script do concorrente bloco por bloco, o mais parecido possível com o original. Ex.: "lista de favoritos do algoritmo" vira "a inteligência artificial do LinkedIn decide quem aparece pra recrutadora".
- Idade em faixa ("40, 50 ou 60 anos"), "ter mais idade".
- O anúncio vende só a inscrição na aula: preço e garantia de concorrente ficam de fora.
- Sem promessa numérica sem dado nosso: desafios com prazo e número de entrevistas perdem os números. Dados de terceiros ("80% das vagas não são divulgadas", "o recrutador leva 6 segundos") ficam fora até ter fonte.
- Sem âncora de tempo ("hoje", "ontem").
- Quando pedirem mais especificidade, trocar afirmação genérica por cena concreta (ex.: a recrutadora digitando um cargo e filtrando, a lista aparecendo).

## Dados do AEN para os roteiros
- **Autoridade do Marco**: recoloca profissionais no mercado há 10 anos e já recolocou mais de 1.087 pessoas.
- **Estáticos** são liberados na oferta 2 com o texto de feed padrão.
- **Depoimentos**: pasta do Drive `1JpNqRqiK9IAmFs-EeGSpWp8FzIQiVv2y`, mapeada em `claude/banco-depoimentos-aen.md` (fatos, ângulo de cada caso e id do arquivo). Para casos novos, ler as "Anotações do Gemini" e as gravações com `read_file_content` do Google Drive; os vídeos do Meet e os .mov costumam ter transcrição.
- Casos entram com **trecho do vídeo do próprio aluno**, não narrados pelo Marco. Indicar no roteiro o arquivo e o ponto aproximado da fala, só depois da autorização gravada.

## Depois da busca
A escrita segue a skill `escritor-de-anuncios-aen`: um grupo por vez, corpo completo, parar para revisão antes do próximo. Roteiros vão para `claude/roteiros-remessa-mercado.md`. Códigos AD, V, C e G são emitidos na aprovação da copy, conferindo o maior AD da conta naquele momento.

Sugira repetir a busca uma vez por mês para ver quem continua no ar e quem está multiplicando cópias.