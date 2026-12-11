---
name: "esteira-ads-aen"
description: "Conduzir a esteira de criação de ads do AEN (busca, copy, edição, publicação): ver o que está parado em cada etapa e chamar a skill certa. Usar quando pedirem rodar a esteira, status dos ads ou próximo passo."
---

# Esteira de criação de ads do AEN

Orquestra quatro skills que já existem. Esta skill **não refaz o trabalho delas**: lê o quadro, descobre o que está parado, chama a skill certa e atualiza o quadro.

| Etapa | Skill |
|---|---|
| Achar ads escalados de concorrentes | `busca-ads-escalados` |
| Escrever a copy | `escritor-de-anuncios-aen` |
| Editar a gravação do Marco | `editar-video-ad-aen` |
| Publicar na Meta | `publicar-ad-meta` |

## O quadro de controle

Doc `claude/esteira-ads.md` no projeto "Criação de ads". **Só o Claude atualiza.** Uma linha por anúncio (um por gancho). Os status, em ordem:

`ideia` → `copy em revisão` → `aprovada` → `aguardando gravação` → `gravado` → `editado` → `publicado` (ou `descartado`)

Para editar: `project_read`, mudar as linhas, `project_write` do doc inteiro. Sempre registrar a data na coluna "Atualizado" e uma linha no "Histórico das rodadas".

## Painel ao vivo

Página "Palco da esteira de ads" (https://claude.ai/artifact/AHCZ8NwLMZvmJM6acTHyiF, slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`). Mostra cada pequeno passo da esteira em tempo real, com um cenário por etapa (busca, copy, edição, publicação), a partir do banco da própria página. Desde 11/12/2026 ela substitui o painel antigo "Esteira de ads AEN ao vivo" (slug `662750ce-f1aa-4e4c-9a4a-5e2db7f6ac31`), que não recebe mais escrita. **A esteira e toda skill que ela chamar escrevem nele enquanto trabalham**, com `mcp__claude-artifacts__db_write` (carregar com ToolSearch; ler com `db_get` antes de mexer num documento que já existe, porque toda escrita em documento existente pede `ifVersion`). Uma escrita por vez.

- **`rodada/atual`** (um documento): no início da rodada, `set` com `estado: "rodando"`, `inicio` (ISO com -03:00), `origem` (`agendada` ou `manual`), `skill`, `etapa`, `passo`. A cada passo, `merge` de `skill`, `etapa` (chave da estação abaixo), `alvo` (AD ou ID do item), `passo` (frase curta: "Gerando avatar no HeyGen"), `detalhe` e `progresso` (0 a 1, quando der para medir). Ao parar num portão humano, `estado: "aguardando"` e o `passo` diz quem precisa decidir. No fim, `set` com `estado: "ociosa"`, `fim`, `resumo` (uma linha) e `proxima` (ex.: "seg 14/12, 8h37").
- **`ads/<id>`** (um por anúncio; id = AD#### quando houver, senão o T-#### ou o codinome): campos `ad`, `nome`, `codigo`, `grupo`, `teste`, `status`, `ativo` (só publicado), `parado` (true quando segurado por decisão), `nota`, `pasta`, `meta`, `ordem` (número do AD, ou 2000+ sem AD), `atualizado`. Sempre que uma linha do quadro mudar, `merge` no documento dela na mesma hora. Quando o item sem AD ganhar AD, criar `ads/AD####` e apagar o documento antigo.
- **`eventos/<AAAAMMDD-HHMMSS>`** (um por acontecimento): `ts`, `skill`, `ad`, `msg` (frase curta em português), `tipo` (`info`, `move` quando muda de estação, `gate` quando para em portão humano, `ok` quando publica ou termina, `erro`). Mais `rodada` (o `inicio` da rodada como `AAAAMMDD-HHMM`, igual em todos os eventos dela), `acao` e `dados` (abaixo). Registrar **um evento por pequeno passo, na hora em que ele acontece**: início e fim da rodada, cada mudança de estação, cada portão, cada erro e cada passo das tabelas de ações.

Chaves das estações em `status` e `etapa`: `ideia`, `revisao`, `aprovada`, `gravacao`, `gravado`, `editado`, `publicado`, `descartado`.

**Conteúdo de cada passo (`acao` e `dados`).** O palco encena o conteúdo real do trabalho: os ads achados pipocam um a um, a copy é escrita palavra a palavra, os clipes entram na timeline, o pacote é montado campo a campo. Para isso cada evento leva `acao` (o tipo do passo) e `dados` (o conteúdo). Regras:
- Gravar o conteúdo inteiro de uma vez; o palco cuida de mostrar aos poucos. Não fatiar texto em vários eventos.
- Tempos em segundos. Texto curto e limpo. Nada de token, chave, link assinado ou dado pessoal de aluno em `dados`.
- Evento sem `acao` continua valendo: aparece como passo no registro e como nota no cenário.
- Cada skill chamada tem a própria tabela de ações na seção "Palco ao vivo" dela. As da esteira:

| acao | dados | quando |
|---|---|---|
| `quadro.inicio` | nada | ao abrir a rodada; `msg` diz o objetivo |
| `quadro.conferencia` | `fontes: ["quadro","drive","meta"]` (as já conferidas), `contagem: {ideia, revisao, gravacao, gravado, editado, publicado}` | depois de ler o quadro e conferir Drive e Meta |
| `quadro.fim` | `contagem` | ao fechar a rodada, com `tipo: ok` |

Com a esteira parada o palco passa a última rodada em reprise, então vale fechar toda rodada com `quadro.fim` e `rodada/atual` em `ociosa`.

O painel não substitui o quadro: o doc `claude/esteira-ads.md` continua sendo a fonte oficial. Se uma escrita no painel falhar, seguir o trabalho e avisar no fim.

## Diário visual no Google Doc

Google Doc "Esteira de ads AEN ao vivo" (`1XCbkGkHYBTf2E7DTT2N2MPfFiLzD1WRYOaqGSGw6JeE`, pasta `1yrkR66MdGxdda_Enu3qvgTlqj_BNWSjs`), criado em 10/12/2026 para mostrar a outras pessoas as skills trabalhando. Escrito junto com o painel ao vivo, pela esteira e por toda skill que ela chamar, a cada pequeno passo.

**Chave liga/desliga.** Linha "Diário visual (Google Doc ...): ligado" no topo de `claude/esteira-ads.md`, que a rodada já lê no passo 1. Com `desligado`, não escrever nada no doc. "Rodar sem diário" desliga só naquela rodada. Quando pedirem para ligar ou desligar: trocar a palavra na linha do quadro e, no doc, `replaceAllText` com `{"text":"Escrita ao vivo: .*","searchByRegex":true}` para `Escrita ao vivo: ligada` ou `desligada`. A rodada agendada segue a mesma chave.

**Formato.** Topo fixo (título, linha "Agora", linha "Escrita ao vivo", tabela das etapas, legenda). Depois, as rodadas em ordem, da mais antiga para a mais recente:
- Título 2 por rodada: `Rodada DD/MM HH:MM, manual|agendada: <objetivo em poucas palavras>`.
- Título 3 quando cada etapa começa: `1. Busca`, `2. Copy`, `3. Edição`, `4. Publicação`, `Ads prontos`. Título sem emoji.
- Uma linha por passo: `HH:MM  <ícone> <frase curta>`, até 15 palavras. Ícones: ▶ passo, 💭 decisão ou pensamento da skill (o que escolheu, descartou e por quê), ⏸ portão humano (quem decide), ✅ concluído, ⚠ erro, 🖼 prints. Sem id longo; AD e codinome podem.
- Prints: linha `🖼 <legenda>` e, logo abaixo, até 8 mini-prints lado a lado com largura de 54 pt (menos de 10% da página de 612 pt; a altura sai proporcional).

**Linhas, prints e "Agora": sem ler o doc.** O doc sempre termina num parágrafo vazio; tudo entra no fim com `endOfSegmentLocation: {}` e sem `writeControl` (anexar no fim não depende de posição). Um `update_doc` por passo, juntando o que acontece junto:
```json
[{"insertText":{"endOfSegmentLocation":{},"text":"09:14  ▶ Varrendo a Biblioteca: 6 buscas no BR\n"}},
 {"replaceAllText":{"containsText":{"text":"Agora: .*","searchByRegex":true},"replaceText":"Agora: busca, varrendo a Biblioteca de Anúncios"}}]
```
Prints, numa chamada só: `insertText` com `🖼 <legenda>\n`; para cada imagem um `insertInlineImage` (`endOfSegmentLocation: {}`, `uri`, `objectSize.width` 54 PT) e um `insertText` de `" "` entre elas; fechar com `insertText` de `"\n"`. No fim da rodada, "Agora" volta para `Agora: esteira ociosa, próxima rodada <quando>`.

**Títulos: só ao abrir rodada ou etapa.** Precisam de posição. `read_doc` (o resultado sai salvo em arquivo; não trazer para o contexto) e `python <google-workspace>/scripts/docs_index.py outline <arquivo>`: a primeira linha dá o `revisionId` e a última dá `body end: E`. Uma chamada com `writeControl.requiredRevisionId`: `insertText` de `"<título>\n"` em `location.index` E-1, e `updateParagraphStyle` de E-1 até E-1+len(título) com `namedStyleType` HEADING_2 (rodada) ou HEADING_3 (etapa) e `keepWithNext: true`. O parágrafo vazio do fim continua normal (testado em 10/12/2026).

**De onde vêm os mini-prints.**
- Busca: o frame de cada ad no dataset do Apify (`snapshot.videos[0].video_preview_image_url`; no estático, `snapshot.images[0].resized_image_url`), pedido junto no `get-dataset-items`. A URL do fbcdn entra direto no `insertInlineImage` (testado). Amostra de até 8, um ou dois por anunciante escalado.
- Copy: sem print. Linhas 💭 com a fórmula escolhida, o gancho e por que ficou.
- Edição: 2 ou 3 quadros do bruto, o corte base e os stills da verificação (print, tela dividida, legenda, CTA). Quadro local precisa de URL: subir pelo bucket da entrega de vídeo e usar a URL assinada; o Google copia a imagem para o doc, então dá para apagar logo depois.
```bash
K=sb_publishable_L7AKcX5uZKd9l2zuuaE6-w_80Lcg2EA; P=https://mropvwucjkikuqxhmxbx.supabase.co/storage/v1
ffmpeg -loglevel error -y -ss 1 -i ENTRADA -frames:v 1 -vf scale=216:-2 -q:v 4 mini.jpg   # imagem: tirar -ss e -frames
N=handoff/log/<codinome>/$(date +%s)-01.jpg
curl -s -X POST "$P/object/ads-temp/$N" -H "apikey: $K" -H "Authorization: Bearer $K" -H "Content-Type: image/jpeg" --data-binary @mini.jpg
curl -s -X POST "$P/object/sign/ads-temp/$N" -H "apikey: $K" -H "Authorization: Bearer $K" -H "Content-Type: application/json" -d '{"expiresIn":3600}'   # URL = $P + signedURL
# depois de inserir: DELETE $P/object/ads-temp com {"prefixes":["$N", ...]}
```
- Publicação e "Ads prontos": `get_ads` com `fields="name,creative.thumbnail_width(270).thumbnail_height(480){thumbnail_url}"` dá a capa de cada anúncio em 270x480 (testado). Uma linha ✅ por AD com o codinome e o print. Antes de publicar, usar o quadro de 1 s de cada master pelo bucket.

Se uma escrita no diário falhar, tentar uma vez de novo, seguir o trabalho e avisar no fim. O diário nunca segura a esteira.

## Regras fixas

1. **O AD é emitido na aprovação da copy** (decisão de 30/11/2026). Na hora, conferir o maior AD da conta na Meta (`get_ads` com `fields="name"`, `limit=50`) **e o maior AD já emitido no doc "Script Vídeo Ads AEN"**, e numerar a partir do maior dos dois. Antes da aprovação a linha fica "(sem AD)".
2. **Três portões humanos.** A esteira nunca pula: aprovação da copy (Aen), gravação (Marco), e conta/campanha/verba da publicação (Tamyres). Entre eles, avança sozinha.
3. **Edição: um roteiro por conversa.** A skill de edição mede que uma conversa com 10 roteiros custou 44 milhões de tokens. Numa rodada com vários roteiros em `gravado`, editar só um nesta conversa e listar os outros como próximos, ou abrir cada um em sessão própria.
4. Cada skill segue as próprias regras. Se o quadro divergir do que está no Drive ou na conta, o Drive e a conta vencem: corrigir o quadro e avisar.

## Rodada da esteira ("rodar a esteira", "status dos ads")

1. Ler `claude/esteira-ads.md`.
2. Conferir o mundo real, com economia de token:
   - **Drive**: buscar arquivos novos dos codinomes em andamento com `mcp__Google_Drive__search_files`, `excludeContentSnippets: true`, por título (`title contains '<codinome>'`) ou por data (`'1QJrHmms28i4Z9jub1nC2krzkx5Lk-CnB' in ancestors and modifiedTime > '<última rodada>'`). Arquivo `-bruto.MOV` novo leva a linha para `gravado`; `AD####-<código>.mp4` leva para `editado`.
   - **Meta**: `get_ads` com `fields="name,effective_status"` e `limit=30`. AD da esteira que aparece na conta vira `publicado`.
   - **Doc de gravação** "Script Vídeo Ads AEN" (`1VGm-HacACVKAeuUoXXQeieXKzUNFyAWuR3rfY3Vtt6A`): só quando houver linha em `copy em revisão`, para ver se o Aen aprovou.
3. Atualizar o quadro e o painel ao vivo (documentos `ads/*`, eventos e `rodada/atual`).
4. Responder com um resumo curto por etapa: quantos anúncios em cada status, o que dá para fazer agora e o que depende de quem. Nada de passo a passo.
5. Oferecer a próxima ação que não depende de humano (escrever o próximo grupo, editar o próximo roteiro gravado, publicar o que está editado) e, se a pessoa disser sim, chamar a skill correspondente.

## Ao chamar cada skill

- **Fila de testes** (decisão de 02/12/2026): a origem das linhas `ideia` é o doc `claude/fila-de-testes.md`, mantido pela skill `estrategia-escala-ads-aen`. Desde 03/12/2026 o cartão segue sozinho quando há vaga, sem aprovação do lote: criar uma linha `ideia` para cada cartão que ainda não esteja no quadro, com o ID do teste (T-####), o tipo, a fórmula, a variável e o controle na coluna "Grupo de origem". Só não entra o cartão com status "Aguardando aprovação". Sempre que a etapa de um anúncio de teste mudar no quadro (copy aprovada, gravado, editado, publicado), atualizar também o `status` e o `falta` do cartão na tabela `ads_testes` do Supabase (`mropvwucjkikuqxhmxbx`), que alimenta o painel "Mineração de ads AEN". Quando um anúncio do cartão for publicado, avisar o ID do teste na resposta para a estratégia acompanhar.
- **Busca**: quando pedirem a busca fora da rodada da estratégia, depois de salvar os docs de referência e modelagem, criar uma linha `ideia` por grupo novo no quadro.
- **Escritor**: um grupo por vez, parar para revisão. Ao entregar, linha vai para `copy em revisão`. Quando o Aen aprovar, emitir os ADs (regra 1), criar uma linha por gancho e **levar o roteiro na mesma hora para o doc "Script Vídeo Ads AEN"** (pedido da Tamyres em 30/11/2026); com o roteiro no doc, a linha vai direto para `aguardando gravação`. Atualizar também a planilha espelho "Esteira de ads AEN: status por anúncio" (https://claude.ai/artifact/U3PdJtrFjhS3bNKk1iFT4V).
- **Edição**: só linhas `gravado`. Ao confirmar o vídeo no Drive, `editado`, com o id do arquivo.
- **Publicação**: só linhas `editado`, e só depois de a Tamyres confirmar conta, campanha e verba (ou de existir briefing que diga). Ao criar o anúncio, `publicado`.

## Rodada agendada (segunda-feira)

Quando a rodada vier do agendamento semanal, ninguém responde perguntas:

1. Não rodar a busca de concorrentes: desde 02/12/2026 ela é chamada pela rodada semanal da `estrategia-escala-ads-aen`. Ler `claude/fila-de-testes.md` e criar as linhas `ideia` dos cartões que ainda não estão no quadro, menos os que estão com status "Aguardando aprovação".
2. Fazer a rodada da esteira (passos 1 a 3 acima).
3. **Não** escrever copy, **não** editar e **não** publicar: tudo isso tem portão humano ou é caro demais para rodar sem alguém olhando.
4. Registrar no histórico do quadro e terminar com um resumo da semana: quem está escalando no mercado, o que mudou de status, o que está parado e em quem.