---
name: "publicar-ad-meta"
description: "Publicar anúncio nas contas de Meta Ads do AEN (BR e MX) a partir do código do criativo e do vídeo já editado no Drive. Usar quando pedirem para subir anúncio, publicar ad, programar criativo ou colocar anúncio no ar."
---

# Publicação de anúncio na Meta, AEN

Fecha a cadeia das outras skills: `escritor-de-anuncios-aen` entrega a copy e o código,
`editar-video-ad-aen` entrega o vídeo no Drive, e aqui o anúncio vai para o ar.
Validada em produção em 21/10/2026, com 30 anúncios (AD1108 a AD1137).

## Palco ao vivo

A página "Palco da esteira de ads" (slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`) mostra este trabalho em tempo real. Escrever nela a cada pequeno passo, do jeito descrito na seção "Painel ao vivo" da skill `esteira-ads-aen` (`mcp__claude-artifacts__db_write`, uma escrita por vez): `merge` do `passo` em `rodada/atual` e um documento novo em `eventos/<AAAAMMDD-HHMMSS>` com `ts`, `skill`, `ad`, `msg`, `tipo`, `rodada`, `acao` e `dados`. Quando a skill for chamada fora de uma rodada da esteira, abrir `rodada/atual` no início (`estado: "rodando"`) e fechar no fim (`estado: "ociosa"`, `fim`, `resumo`).

Gravar o conteúdo real e inteiro em `dados`; o palco encena aos poucos. Nada de token, chave, link assinado ou dado pessoal de aluno. Se uma escrita falhar, seguir o trabalho e avisar no fim: o palco nunca segura a publicação.

| acao | dados | quando |
|---|---|---|
| `pub.conferencia` | `codigo`, `nome`, `video` | passo 1 |
| `pub.link` | `curto`, `destino` | passo 2, com o link do Atalho criado |
| `pub.criativo` | `titulo`, `texto`, `cta` | passo 3.3 |
| `pub.destino` | `conta`, `campanha`, `conjunto`, `verba` | passo 3.4, com o que a Tamyres confirmou |
| `pub.upload` | `arquivo`, `tamanho_mb` | passo 3.1, ao enviar o vídeo |
| `pub.processamento` | `status` | passo 3.2, enquanto a Meta processa |
| `pub.anuncio` | `conta`, `campanha`, `conjunto`, `nome`, `status` | passo 3.5, com o anúncio criado |
| `pub.gate` | `quem` | sempre que parar para alguém decidir ou ligar; `tipo: gate` |
| `pub.ligado` | `status` | passo 3.7, depois de ligar; `tipo: ok` |

Usar nomes, nunca ids de conta, campanha, conjunto ou anúncio. Em `pub.link`, `destino` é o nome da página (ex.: "Página da aula"), sem a URL com parâmetros.

## Fontes de verdade, nesta ordem

1. O briefing da remessa, quando existir. Ele traz conta, campanha, verba e nomes
   decididos para aquela leva (exemplo: `claude/briefing-ganchos-mx-2026-10-27.md`).
2. `claude/padrao-anuncios-oferta2.md`, **para qualquer anúncio da oferta 2**. Ele vence o
   processo geral, porque a of2 difere dele em cinco pontos.
3. `claude/processo-publicacao-ads-meta.md`, para o resto.

`claude/ganchos-legenda-e-performance.md` tem a legenda dos códigos G e o hook rate de
cada gancho. **Não é desta skill decidir gancho**, mas leia a legenda quando precisar
conferir se o código G do nome corresponde ao clipe que o vídeo usa.

**Leia o doc da campanha em questão com `project_read` antes de subir qualquer coisa.** Se
o doc divergir deste arquivo, o doc vence e avise a divergência. Se a estrutura da conta
divergir do doc, **pare e pergunte**: já aconteceu de as campanhas descritas no doc não
estarem mais ativas.

## Economia de contexto, leia antes de começar

Uma leva de 30 anúncios consumiu cerca de 65 mil tokens na primeira vez, e perto de
metade disso era evitável. As regras abaixo cortam o desperdício sem perder conferência.
Elas valem para toda chamada desta skill.

**1. Nunca chame leitura da Meta sem `fields`.** `get_ads`, `get_adsets`,
`get_adset_details` e `get_ad_details` sem `fields` devolvem o `targeting` inteiro e dezenas
de campos por entidade. Para achar o maior AD da conta, `get_ads` com `fields="name"` e
`limit=50` basta, porque a resposta já vem do mais novo para o mais antigo.

**2. Não fique conferindo `video_status` de todo vídeo.** `get_ad_video` não aceita
`fields` e cada vídeo traz URLs assinadas gigantes: custa cerca de mil tokens **por
vídeo**. Conferir 34 vídeos gastou uns 14 mil tokens e não mudou nada. Em criativo de um
único texto e um único título, que é o caso aqui, o processamento não atrapalha: a Meta
atribui a capa real sozinha quando termina, mesmo que o criativo tenha sido montado antes
(verificado, AD1111 estava "processing" e o criativo final saiu com capa certa). Então:
crie os criativos sem passar `thumbnail_url` nem `image_hash` e, se quiser garantia,
confira **2 ou 3 vídeos por amostragem**, não a leva toda. Só criativo multivariante exige
esperar `ready` de verdade.

**3. Ache o vídeo por título, não listando a pasta mãe.** A pasta mãe tem mais de cem
subpastas e listar com paginação gastou uns 6 mil tokens. Use busca por nome, sempre com
`excludeContentSnippets: true`:
`title contains 'AD11' and mimeType contains 'video/'`, ou o codinome do roteiro.

**4. Leia o padrão da campanha uma vez, e escreva no doc.** `get_creative_details` de um
criativo que já roda custa uns 3 mil tokens, porque despeja o `degrees_of_freedom_spec`
inteiro. Faça isso **uma vez por campanha**, registre o padrão no doc do projeto e nas
próximas levas leia o doc, que é dez vezes menor.

**5. No bulk de criativos, sempre `preserve_name: true` e `return_details: false`.** Sem o
segundo, a resposta devolve o `asset_feed_spec` inteiro de cada criativo mais URLs
assinadas, e sozinho multiplica o custo da chamada.

**6. Para muitos conjuntos iguais, duplique em vez de repetir o payload.** Trinta
`create_adset` completos são uns 14 mil tokens só de entrada, porque o `targeting`,
`promoted_object` e `attribution_spec` vão repetidos 30 vezes. Caminho mais barato: crie
**um** conjunto completo, confira, e replique com `duplicate_adset`
(`include_ads: false`, `include_creatives: false`), renomeando depois com
`bulk_update_adsets`. O `name_suffix` só acrescenta sufixo, então o rename é um passo
separado. **Confira o primeiro duplicado** (nome, verba, targeting) antes de disparar os
outros.

**7. Resposta que estoura e vai para arquivo é mais barata que resposta que cabe.** Quando
uma chamada grande for salva em arquivo, não repita a chamada menor: leia o arquivo com
`python3 -I` e imprima só o que precisa. Foi assim que o doc de scripts de 181 mil
caracteres custou quase nada.

**8. Previews: um ou dois anúncios da leva, não os 30.** Todos saem do mesmo molde.

## Insumos que precisam existir antes de começar

| Insumo | Onde |
|---|---|
| Código completo do criativo | arquivo de copy da remessa, briefing, ou o doc de scripts |
| Vídeo final | subpasta do ad no Drive `1QJrHmms28i4Z9jub1nC2krzkx5Lk-CnB` |
| Destino do anúncio | informado pela Tamyres, ou o mesmo do anúncio base |
| Conta, campanha e verba por conjunto | decisão da Tamyres, ou o briefing da remessa |

Faltando qualquer um, pare e pergunte. Não invente destino, não escolha campanha sozinho e
não emita código de criativo: isso é papel do escritor.

O vídeo pronto tem o código completo no nome do arquivo
(`AD1110-indicacaosemqi-V3/W8-...mp4`). Arquivo que ainda termina em `-bruto.MOV` **não
foi editado**: aquele roteiro não está pronto para subir.

## Dados fixos das contas

### AEN-BR

| Item | Valor |
|---|---|
| Conta | act_1687571794605557 (BRL) |
| Página do Facebook | 1011630402283851 |
| Instagram | 17841407250920817 |
| Dataset/Pixel | 1750936201886396 |
| Conversão personalizada | 24087377670893770 |

### AEN-ES-USD (México)

| Item | Valor |
|---|---|
| Conta | act_1495792762261460 (**USD**, verba em dólar) |
| Campanha of2 México | `AEN-ES-USD \| Conversão \| México \| of2 \| 2026-09-28` (6981325119649) |
| Página, Instagram e pixel | confirme na conta antes de usar, não são os do BR |

As demais contas (AEN - ES, IN, Rmkt) têm IDs próprios: confirme no doc antes de usar esta
skill nelas.

## Passo 1. Conferir o código e o nome

1. Um `AD####` por gancho. **Nenhum nome publicável sai com marcador nem com `?`**, do
   tipo `G{1,2,3}` ou `V?/W?`. Código incompleto no briefing é campo a completar antes de
   nomear, não depois.
2. O número não está ocupado **nesta conta**: `get_ads` com `fields="name"` e `limit=50`,
   e pegue o maior `AD####`. O contador é por conta, não é compartilhado, e o doc de
   códigos já esteve desatualizado. **Quando a conta tem irmã que a conexão atual não
   alcança** (AEN-ES-USD e AEN - ES, por exemplo), diga isso à Tamyres e peça confirmação
   antes de queimar a faixa de números.
3. O `W` do código é a sala de webinário que vai ser usada de verdade, e tem de bater com
   o `utm_campaign` que chega no destino.
4. **O código G tem de corresponder ao clipe que o vídeo realmente usa.** Confira contra a
   legenda em `claude/ganchos-legenda-e-performance.md`: G1 é Marco fazendo alguma coisa,
   G2 crazy, G3 tela do LinkedIn, G4 empilhamento (Marco + tela). Um clipe que mostra só a
   tela é G3, não G4. Esse código já foi marcado errado antes (o AD0612 aparece como G0 num
   conjunto e G1 em outro), e como a análise de gancho sai desse campo, errar aqui
   contamina a decisão da próxima remessa. Na dúvida, abra um quadro perto de 1s do vídeo
   e **pergunte**.
5. O doc de scripts lista três ads por roteiro, um por gancho, e é fácil pegar o número
   errado. Confira o código do nome do arquivo contra o gancho do vídeo.

## Passo 2. Link do Atalho

O destino do anúncio é **sempre** um link do Atalho. Base da API
`https://link.admiravelempregonovo.com.br/api/v1`, chave em `ENCURTADOR_API_KEY`.
**A chave costuma não estar no ambiente da sessão**: se `echo $ENCURTADOR_API_KEY` vier
vazio, peça a chave antes de prometer qualquer coisa sobre links.
O domínio muda por idioma: `pt` no BR, `es` no México
(`link.increibleempleonuevo.com`), `en` no MBNJ.

1. Procure link existente: `GET /api/v1/links?busca=<termo>&status=ativo`.
2. Existe e aponta para o destino certo: use o `url_curta` da resposta, sem montar à mão.
3. Não existe: `POST /api/v1/links`, slug curto e falado puxado do `utm_campaign` ou do
   `utm_term`, redirect 302.
4. Existe mas aponta para outro destino: **pergunte** antes de trocar com `PATCH`. Trocar
   destino de link que já roda em anúncio ativo muda para onde o tráfego antigo vai.

**Leia o link inteiro antes de usar** (`GET /api/v1/links/<slug>?dominio=<pt|es|en>`),
porque a lista não mostra regras nem variantes. Um link de teste A/B pode estar sorteando
entre destinos com `utm_campaign` diferentes, e `peso: 0` numa variante significa braço
encerrado, com o histórico preservado. Conferir isso evita subir uma remessa inteira com
um `W` que não corresponde ao que parte do tráfego vai ver.

**UTM, a regra que mais quebra rastreamento:** o Atalho repassa a query do clique mas
**não sobrescreve** o que o destino já define. Então:

- destino com `utm_campaign` próprio: **não** repita `utm_campaign` no `url_tags` do
  anúncio, porque ele seria ignorado;
- destino com `utm_source`, `utm_medium`, `utm_term` ou `utm_content` próprios: as UTMs do
  anúncio morrem, o `utm_medium={{ad.name}}` nunca chega no Supabase e a análise por
  criativo para de funcionar sem nenhum erro aparecer. Nesse caso, pare e resolva o
  destino antes de subir.

Deixe `repassar_query` no padrão (true).

## Passo 3. Subir na Meta (Pipeboard)

### 3.1 Vídeo

`upload_ad_video_file` com `drive_file_id` **só funciona se o Pipeboard tiver conexão de
Google Drive**, e normalmente não tem (erro "No Google Drive connection found"). Não
insista nem mande a pessoa conectar: o caminho validado é a URL de download direto do
Drive, que a Meta busca sozinha:

```
https://drive.usercontent.google.com/download?id=<DRIVE_FILE_ID>&export=download&confirm=t
```

Um vídeo: `upload_ad_video` com essa `video_url`. Vários: `bulk_upload_ad_videos`, até 50
por chamada, que subiu 29 vídeos de uma vez sem falha. Os arquivos precisam estar
compartilhados por link.

### 3.2 Processamento

Leva 1 a 3 minutos por vídeo e, no criativo simples desta skill, **não precisa ser
esperado** (ver a regra 2 da economia de contexto). Siga para os conjuntos e os criativos.

### 3.3 Criativo

`create_ad_creative`, ou `bulk_create_ad_creatives` para volume (máximo 50 por chamada),
sempre com `preserve_name: true` e `return_details: false`.

Campos, conforme o doc da campanha:

- `page_id` e `instagram_user_id` da conta em questão
- `video_id` do 3.1, sem `image_hash` e sem `thumbnail_url`, para a Meta usar a capa
  automática, que é o que a of2 faz
- `message`: o texto de feed da campanha, copiado de um criativo que já roda nela. **Em
  remessa de gancho, o texto, o link e as `url_tags` são os mesmos do anúncio base**, para
  o gancho ser a única variável
- `call_to_action_type`: `LEARN_MORE`
- `link_url`: o link do Atalho do passo 2
- `url_tags`: conforme a regra de UTM do passo 2
- `disable_all_enhancements: true` desliga as melhorias do Advantage+ de uma vez, em vez
  de listar dezenas de chaves em `creative_features_spec`
- `destination_spec` com `website_destination_optimization` em `OPT_OUT`. Sem esse campo a
  Meta deixa a otimização de destino **ligada** por padrão e pode mandar o clique para
  outra página do site, tirando o lead da sala certa
- `contextual_multi_ads`: `OPT_OUT`
- `site_links_spec`: só quando o doc daquela campanha pedir. A of2 não usa

Criativo na Meta é imutável. Sala nova, LP nova ou mudança nesses ajustes pede criativo
novo, não edição.

### 3.4 Campanha e conjunto

Criativo entrando em campanha que já roda: **espelhe os conjuntos que já estão nela**
(`get_adsets` com `fields`) em vez de aplicar o padrão genérico. Misturar posicionamento,
idade ou objetivo dentro da mesma campanha deixa os resultados incomparáveis.

Para mais de uns cinco conjuntos iguais, use o caminho da regra 6: um completo, confere,
e `duplicate_adset` para o resto.

**Posicionamentos:**

- CBO Advantage+ e a campanha da oferta 2 no BR: entrega automática. Não passe
  `publisher_platforms` nem lista de posicionamentos.
- ABO de mineração: lista manual, **sem Facebook Feed e sem Facebook Marketplace**.
  - `publisher_platforms`: facebook, instagram, messenger
  - `facebook_positions`: story, instream_video, facebook_reels, facebook_reels_overlay,
    profile_feed, search, right_hand_column, notification
  - `instagram_positions`: stream, story, reels, explore_home, profile_feed, ig_search
  - `messenger_positions`: story
- México: Instagram feed, stories e reels, mais Facebook stories e reels. **Sem Facebook
  Feed e sem Marketplace.**

**Idade com Advantage+ Audience:** a Meta **recusa** `age_min` acima de 25 (erro 100,
subcode 1870188). Idade mínima maior entra só como sugestão, em `age_range`. Para "a partir
de 40", use `age_min: 25`, `age_max: 65`, `age_range: [40, 60]` e nomeie o conjunto
`40-60`. Piso duro de 40 exigiria `advantage_audience: 0`, o que muda o modo de
segmentação: não faça isso sem decisão da Tamyres.

Nomes de conjunto:

- of2 BR: `40-60 | BR | Advantage | oferta2 | AD####`
- mineração BR: `25-54 | BR | TESTE | AD#### | <código> | lp<x> vw<n> | <data>`
- México: `40-65 | MX | AD####-<codinome>-V# | <gancho> | <data>`

Verbas iniciais já decididas: of2 BR a R$ 10/dia por conjunto; México a **US$ 5/dia** por
conjunto. Campanha nova de escala (**só com aprovação, e só segunda ou terça**):
`create_campaign` `OUTCOME_SALES` CBO a R$ 250/dia; conjunto com
`optimization_goal: OFFSITE_CONVERSIONS`, `billing_event: IMPRESSIONS`,
`bid_strategy: LOWEST_COST_WITHOUT_CAP`,
`promoted_object: {pixel_id: <pixel da conta>, custom_event_type: PURCHASE}`,
`destination_type: WEBSITE`, atribuição 7 dias clique e 1 dia visualização,
`is_dynamic_creative: false`.

### 3.5 Anúncio

`create_ad`, ou `bulk_create_ads` para volume (máximo 50), com `status: PAUSED` e nome
`AD#### | <código completo de copy>`. O `utm_medium` vem do nome do anúncio, então o nome
é o que chega no Supabase: nome errado quebra a análise por criativo e não tem conserto
retroativo.

### 3.6 Conferir antes de ligar

`get_ad_previews` em feed e story de um ou dois anúncios da leva, e `get_ad_details` com
`fields` em um deles para ver nome, link, `url_tags` e `destination_spec` como a Meta
gravou. Mostre à Tamyres e **só ligue com o ok**.

### 3.7 Ligar

**O `create_adset` também nasce PAUSED.** Ligar só os anúncios deixa tudo parado. Ative os
dois níveis: `bulk_update_adsets` e depois `bulk_update_ads`, com `status: ACTIVE`.

As duas ferramentas de bulk update aceitam **no máximo 20 entidades por chamada**, mesmo
com `limit` maior: 30 conjuntos viram duas chamadas. Confira por amostragem com
`get_adset_details` e `get_ad_details` (com `fields`), porque a Meta pode reverter o status
de conjunto novo alguns minutos depois.

`effective_status: IN_PROCESS` logo depois de criar é normal, é a revisão da Meta, e
`PENDING_REVIEW` algumas horas depois também: na leva de 21/10, 7 dos 30 ainda estavam em
revisão 5 horas depois, sem nenhuma reprovação.

**Em teste de gancho, o anúncio base continua rodando** como controle sem gancho. Não
pause o base, e **não edite segmentação de nenhum dos dois por 5 dias**, ou a comparação
morre.

## Passo 4. Checar depois de ligar

Agende a checagem para 2 a 3 horas depois, com `send_later`, e nela:

1. `get_insights` por ad. `effective_status` ativo com gasto zerado quer dizer que algo
   travou. Confira também `DISAPPROVED` e `WITH_ISSUES`.
2. Lead no Supabase (`mropvwucjkikuqxhmxbx`) com `utm_medium` igual ao nome do ad. Vindo
   vazio, suspeite primeiro das UTMs do destino do Atalho.
3. Evento no dataset da conta, via Edge Function `meta-capi`.
4. Cliques do Atalho contra cliques da Meta. Divergência grande indica slug errado ou link
   antigo reaproveitado.

Diga à Tamyres quanto a campanha passou a gastar por dia e em quantos dias cada criativo
chega ao teto de R$ 250 da regra de pausa com a verba escolhida. A R$ 10/dia são 25 dias,
ou seja, a decisão por venda não vem na primeira semana: isso precisa estar dito, não
subentendido.

**Em remessa de gancho, a leitura é outra e exige 5 dias de dados:** hook rate de cada
anúncio novo contra o seu base, inscrição sem queda e CPM menor. Hook que sobe com
inscrição caindo é gancho que trouxe curioso, o padrão conhecido do G9 e do G10.

## Onde parar e perguntar

- Qualquer insumo faltando, ou código que não bate com o vídeo.
- Código com `?` ou com marcador de gancho ainda por resolver.
- Dúvida sobre qual G o clipe é.
- Faixa de número AD que pode estar ocupada numa conta irmã fora do alcance da conexão.
- Estrutura da conta diferente do que o doc descreve.
- Link do Atalho existente apontando para outro destino, ou destino com UTM própria.
- Campanha ou conjunto novo de escala, que também só sobe segunda ou terça.
- Ligar o anúncio: a ativação é sempre com ok humano.
- Desligar o Advantage+ Audience para cravar idade mínima.
- Erro da Meta que você não entendeu. Relate o erro exato e não tente a mesma chamada
  várias vezes, porque criativo e vídeo duplicados sujam a conta.

## Depois de publicar, atualize o doc

Se a campanha tiver padrão próprio que o processo geral não descreve, escreva no projeto
Meta ads, como foi feito com `claude/padrao-anuncios-oferta2.md`. A próxima rodada desta
skill lê esse doc, e sem ele repete o padrão errado e gasta contexto redescobrindo o que
já era sabido.

## O que esta skill não faz

Não escreve copy (é do `escritor-de-anuncios-aen`), não edita vídeo (é do
`editar-video-ad-aen`), não escolhe gancho nem interpreta hook rate (é do `sniper-aen`,
com os dados de `claude/ganchos-legenda-e-performance.md`), e não decide escala nem ajusta
verba (é da tarefa agendada diária e das regras do doc).