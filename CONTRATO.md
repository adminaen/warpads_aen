# Contrato de dados do palco

Banco da página "Palco da esteira de ads", slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`.
Escrever com `mcp__claude-artifacts__db_write` (uma escrita por vez; documento que já existe pede `ifVersion`).

É o mesmo formato do painel antigo ("Esteira de ads AEN ao vivo"), com dois campos novos em cada
evento: `acao` e `dados`. Evento sem esses campos continua valendo: aparece como passo no registro e
como nota no cenário.

## Documentos

- `rodada/atual`: igual ao painel antigo (`estado`, `inicio`, `origem`, `skill`, `etapa`, `alvo`,
  `passo`, `detalhe`, `progresso`, `fim`, `resumo`, `proxima`). Cada troca de `passo` já vira um
  passo no palco.
- `ads/<id>`: igual ao painel antigo. Alimenta a "Fila de anúncios".
- `eventos/<AAAAMMDD-HHMMSS>`: `ts`, `skill`, `ad`, `msg`, `tipo` (`info`, `move`, `gate`, `ok`,
  `erro`) e, quando houver conteúdo para mostrar, `acao` e `dados`. Opcional: `rodada` (um id igual
  para todos os eventos da mesma rodada; sem ele, a reprise agrupa por dia).

Regra de ouro: **um evento por pequeno passo, na hora em que ele acontece**, com o conteúdo real em
`dados`. O palco cuida de encenar aos poucos. Tempos em segundos. Nada de segredo, token ou dado
pessoal de aluno em `dados`.

## Ações e o que o palco faz com cada uma

### Esteira (`skill: esteira-ads-aen`)
| acao | dados | na tela |
|---|---|---|
| `quadro.conferencia` | `fontes: ["quadro","drive","meta"]`, `contagem: {ideia, revisao, gravacao, gravado, editado, publicado}` | fontes acendem, barras por estação |
| `quadro.inicio`, `quadro.fim` | `contagem` opcional | frase de abertura ou fecho da rodada (`tipo: ok` no fim) |

### Busca (`skill: busca-ads-escalados`)
| acao | dados | na tela |
|---|---|---|
| `busca.consultas` | `pais`, `consultas: [texto]` | buscas digitadas na barra |
| `busca.ads` | `ads: [{anunciante, gancho, dias, copias, formato}]` (pode mandar em vários eventos) | um card pipoca por anúncio |
| `busca.descarte` | `anunciantes: [nome]`, `motivo` | cards desses anunciantes apagam |
| `busca.anunciantes` | `anunciantes: [{nome, ativos, sinal: "forte"\|"médio"\|"fraco"}]` | ranking de sinal de escala |
| `busca.transcricao` | `itens: [{anunciante, gancho}]` (a fala transcrita) | fala digitada no card em foco |
| `busca.modelo` | `anunciante`, `formula`, `gancho`, `porque` | o modelo escolhido ganha destaque |

### Copy (`skill: escritor-de-anuncios-aen`)
| acao | dados | na tela |
|---|---|---|
| `copy.briefing` | `codinome`, `formula`, `mecanismo`, `apresentador`, `teste`, `oferta`, `publico`, `modelo` | fichas do briefing |
| `copy.corpo` | `texto` (parágrafos separados por `\n`), `titulo` opcional | corpo escrito palavra a palavra |
| `copy.ganchos` | `ganchos: [{ad, texto}]` | cada abertura escrita e marcada |
| `copy.roteiro` | `cenas: [{tela: "cheia"\|"dividida"\|"print"\|"ranking"\|"gancho", tarja, fala}]` | roteiro de edição cena a cena |
| `copy.checagem` | `itens: [{regra, ok}]` | checagens das regras fixas |
| `copy.revisao` | `selo` opcional; `tipo: gate` | carimbo "EM REVISÃO" e portão do Aen |
| `copy.aprovada` | `ads: ["AD1185", ...]` | carimbo "APROVADA" e ADs emitidos |

### Edição (`skill: editar-video-ad-aen`)
| acao | dados | na tela |
|---|---|---|
| `edicao.insumos` | `apresentador`, `voz`, `avatar`, `roteiro`, `ganchos` (número), `depoimentos: [nome]` | lista de insumos |
| `edicao.narracao` | `dur`, `lufs`, `variacoes`, `arquivo` | onda de áudio desenhada na trilha |
| `edicao.avatar` | `look`, `aspecto`, `arquivo` | clipe de vídeo carregando, monitor liga |
| `edicao.transcricao` | `palavras` | marcações na trilha de legenda |
| `edicao.decupagem` | `dur` (final), `dur_bruto`, `pausa`, `cortes: [[ini, fim], ...]` | trechos e pontos de corte |
| `edicao.corte` | `lufs`, `pico` | áudio normalizado |
| `edicao.camadas` | `tarjas: [{ini, fim, texto}]`, `apoios: [{ini, fim, tipo, nome}]`, `legendas: [{ini, fim, texto}]` ou um número | clipes entram nas trilhas; o monitor acompanha a agulha |
| `edicao.ganchos` | `variacoes: [{ad, clipe, dur}]` | variações de gancho trocando |
| `edicao.render` | `bloco`, `total`, `ad` (um evento por bloco) | blocos de render enchendo |
| `edicao.verificacao` | `quadros: [{rotulo, ok}]` | folha de contato |
| `edicao.entrega` | `arquivo`, `tamanho_mb` | master entregue no Drive |

### Publicação (`skill: publicar-ad-meta`)
| acao | dados | na tela |
|---|---|---|
| `pub.conferencia` | `codigo`, `nome`, `video` | primeiras linhas do pacote |
| `pub.link` | `curto`, `destino` | link do Atalho |
| `pub.criativo` | `titulo`, `texto`, `cta` | texto do criativo |
| `pub.destino` | `conta`, `campanha`, `conjunto`, `verba` | destino e verba |
| `pub.upload` | `arquivo`, `tamanho_mb` | pacote fecha e viaja até a Meta |
| `pub.processamento` | `status` | Meta respondendo |
| `pub.anuncio` | `conta`, `campanha`, `conjunto`, `nome`, `status` | conta, campanha, conjunto e anúncio acendem |
| `pub.gate` | `quem`; `tipo: gate` | chave em espera (Tamyres) |
| `pub.ligado` | `status`; `tipo: ok` | chave liga |

## Trecho para colar nas skills

Substituir, na seção "Painel ao vivo" da `esteira-ads-aen`, o slug do painel por
`4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8` e acrescentar:

> Cada evento leva também `acao` e `dados`, conforme o `CONTRATO.md` do repositório `warpads_aen`.
> Gravar um evento por pequeno passo, na hora, com o conteúdo real (os ads achados, o texto da copy,
> os cortes e camadas, os campos do pacote). O palco encena aos poucos; não é preciso fatiar o texto.

Nas quatro skills chamadas, acrescentar a mesma frase na parte em que cada uma escreve no painel.
