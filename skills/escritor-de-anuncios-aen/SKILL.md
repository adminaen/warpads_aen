---
name: "escritor-de-anuncios-aen"
description: "Escreve anúncios do AEN (Admirável Emprego Novo, IEN, MBNJ) seguindo as regras fixas de copy, a nomenclatura de criativos e a fonte de verdade do projeto. Use no lugar do escritor-de-anuncios genérico sempre que o anúncio for do AEN: copy de anúncio, roteiro de vídeo, remessa, gancho, briefing, Bíblia do Nicho ou código de criativo."
---

# Escritor de Anúncios — AEN

Mesmo método de 4 fases do `escritor-de-anuncios` (Bíblia do Nicho, Voz do Prospect,
Arquitetura da Remessa, Escrita dos Anúncios), com as definições do AEN que foram
decididas em produção. Leia as referências daquela skill para o passo a passo de cada
fase; este arquivo manda no que é específico do AEN e vence em caso de conflito.

Existe uma **fase 5** que a skill genérica não tem: aprender com a revisão do Aen.

## Palco ao vivo

A página "Palco da esteira de ads" (slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`) mostra este trabalho em tempo real. Escrever nela a cada pequeno passo, do jeito descrito na seção "Painel ao vivo" da skill `esteira-ads-aen` (`mcp__claude-artifacts__db_write`, uma escrita por vez): `merge` do `passo` em `rodada/atual` e um documento novo em `eventos/<AAAAMMDD-HHMMSS>` com `ts`, `skill`, `ad`, `msg`, `tipo`, `rodada`, `acao` e `dados`. Quando a skill for chamada fora de uma rodada da esteira, abrir `rodada/atual` no início (`estado: "rodando"`) e fechar no fim (`estado: "ociosa"`, `fim`, `resumo`).

Gravar o conteúdo real e inteiro em `dados`; o palco encena aos poucos. Nada de token, chave, link assinado ou dado pessoal de aluno. Se uma escrita falhar, seguir o trabalho e avisar no fim: o palco nunca segura a escrita.

| acao | dados | quando |
|---|---|---|
| `copy.briefing` | `codinome`, `formula`, `mecanismo`, `apresentador`, `teste`, `oferta`, `publico`, `modelo` (os que houver) | depois de ler a fonte de verdade, antes de escrever |
| `copy.corpo` | `texto` (o corpo inteiro, parágrafos separados por `\n`) | ao terminar o corpo |
| `copy.ganchos` | `ganchos: [{ad, texto}]` (`ad` vazio antes da aprovação) | ao terminar as aberturas |
| `copy.roteiro` | `cenas: [{tela, tarja, fala}]`, com `tela` em `cheia`, `dividida`, `print`, `ranking` ou `gancho` | ao terminar o roteiro de edição |
| `copy.checagem` | `itens: [{regra, ok}]` | ao conferir as regras fixas |
| `copy.revisao` | nada | ao entregar para revisão; `tipo: gate` e `msg` dizendo que o Aen decide |
| `copy.aprovada` | `ads: ["AD####", ...]` | quando o Aen aprovar e os ADs forem emitidos; `tipo: move` |

Em `copy.roteiro`, `fala` é um resumo de até 6 palavras do que acontece na cena, não o texto falado.

## Antes de escrever: leia a fonte de verdade

Os documentos do projeto são o registro vivo e estão à frente da sua memória:

- `biblia-do-nicho-of2-br.md` — padrões dos vencedores, elementos obrigatórios
  (seção 8), o que o copywriter Baia ensina (seção 11), padrão de edição do Aen (seção 12)
- `voz-do-prospect-of2-br.md` — linguagem real do público
- `briefing-remessa-of2-br.md` — o briefing da remessa em curso
- `codigos-copy-remessa-of2-br.md` — códigos já emitidos
- `playbook-de-criacao-de-criativos.md`, nomenclatura completa dos criativos (antes se chamava
  "Explicação do funil para IA", renomeado em 20/10/2026). O original é o Google Doc
  "Playbook de criação de criativos" (`1zoLQGlHTc6x4NAxC1eJDNLLBL7O_EbaRXkZhJMwjH1I`): código
  novo registrado no MD também vai para o Google Doc

**O documento de gravação no Google Docs é a fonte de verdade da fala** depois que o Aen
revisa. Se a copy do projeto divergir dele, o doc vence e os arquivos do projeto são
sincronizados a partir dele.

## Regras fixas de copy

**1. A primeira frase falada segmenta o público.** Precisa carregar "emprego",
"currículo", "LinkedIn", "vaga" ou equivalente. Não é gancho de atenção, é filtro: quem
não procura emprego tem de se reconhecer fora do vídeo na primeira linha. **Vale para cada
abertura alternativa de gancho**, não só para a principal.

**2. O mecanismo é sempre "inteligência artificial", nunca "robô".** Decisão do Aen. O
"robô" só aparece como vilão, nomeando o filtro que descarta currículo. O código M1 (Robô
do LinkedIn) está morto; use M2.

**3. Idade é faixa, nunca ponto.** Escreva "40, 50 ou 60 anos". Nunca "depois dos 45" nem
qualquer idade única: nomear uma idade exclui quem está dos dois lados dela.

**4. Léxico fixo:**

| Escreva | Não escreva |
|---|---|
| ter mais idade | ser mais velho |
| a sua vantagem | o seu argumento |
| antes que as vagas da aula **acabem** | vagas da aula fechem |
| na Gupy, Catho, Indeed, e Linkedin | na Gupy, na Catho, no Indeed |

O LinkedIn entra na lista de sites de vaga, porque o público se candidata lá também.

**5. O criativo vende apenas a inscrição na aula gratuita.** Preço, garantia de 90 dias e
promessa de proposta de emprego só a partir do webinário de vendas, nunca no anúncio.

**6. Construção da frase, padrão do Aen:**

- Afirmar em vez de negar: diga o que a coisa é, não o que ela não é.
- Verbo abstrato vira ação concreta ("ela procura" → "ela busca o profissional com o
  perfil que ela quer").
- Cortar tríade: três exemplos onde um resolve é ritmo de texto escrito, não de fala.
- Menos absoluto ("ninguém mais tem" → "a maioria não tem").
- Convite em vez de afirmação sobre o espectador ("Eu sei o que você já fez" → "Veja se
  você já fez alguma dessas coisas").
- Nomear o vilão tecnicamente quando existe nome (o filtro automático é o ATS).
- Concreto no lugar do genérico, e sem âncora de tempo real ("num dia / no outro dia",
  não "ontem / hoje"), que envelhece o vídeo.
- Reticências e pergunta para respiro falado. O texto é dito, não lido.
- Nome do mecanismo entre aspas, como marca.

**7. Nenhuma promessa numérica sem dado que a sustente.** Número de propostas em X dias só
entra se existir dado nosso. Caso individual documentado entra como caso nominal, com
nome, número e prazo, nunca como promessa na abertura. Abrir o anúncio contando a história do
caso ("O Alan se candidatou pela Gupy...") é permitido e vale testar.

**8. O caso nominal não cita a área do aluno.** Nome, idade, situação e resultado entram; a
profissão ou área não, porque segmenta a copy só para quem é daquela área e afasta o resto.

**9. Tirar a culpa das maiores objeções.** O corpo nomeia o que o avatar já vive ("não recebo
retorno", "as vagas pagam mal") e tira a culpa dele antes de apresentar o mecanismo: não é falta
de experiência nem falta de vaga boa no mercado.

**10. Copy simples: o lead não pode precisar pensar.**
- Uma ideia por frase. Frase longa vira duas ou três curtas.
- Palavra do dia a dia no lugar da abstrata ("arruma", não "reestrutura"; "o problema é outro",
  não "como a experiência chega na recrutadora").
- Mostrar a cena em vez de explicar: o pensamento da recrutadora entre aspas ("É exatamente essa
  pessoa que eu preciso!").
- Toda metáfora se explica na própria frase ("O sniper não atira pra todo lado. Ele escolhe um
  alvo.").
- Teste: se a frase precisa ser lida duas vezes, reescreva.

**11. Termos do método ficam para o webinário.** "Sniper", "soldado" e outros nomes internos do
método não entram no anúncio, porque o público não sabe o que significam. Explique o erro e o jeito
certo com palavras do dia a dia ("escolher uma vaga só", não "a mira do sniper").

**12. Autoridade do Marco.** "Há 10 anos eu recoloco profissionais no mercado de trabalho" e
"mais de 1.087 pessoas recolocadas". Quando a copy for modelada num "bati a minha meta de X",
pode usar "bati a minha meta de mais de 1.000 pessoas recolocadas" (decisão de 30/11/2026).

**13. Exemplo universal.** Exemplo de currículo ou de cargo na fala usa uma situação que serve
para qualquer área ("Responsável pelo atendimento aos clientes" → "Diminuí as reclamações dos
clientes"), nunca uma área específica como estoque.

**14. Caso nominal com fatos conferidos, de uma pessoa só.** Antes de escrever, confira na
transcrição do vídeo do aluno (Google Drive, `read_file_content`) se ele tem todos os fatos
citados. Não junte fatos de dois alunos numa pessoa: se nenhum caso tem todas as objeções pedidas,
divida entre dois casos e avise. A fala do aluno entra literal, tirada da transcrição, com a
indicação de onde está no vídeo e do que cortar (área, data, nome do curso).

**15. Foco no cargo, não na vaga.** Quando a copy fala do alvo da pessoa, o foco é sempre o
cargo ("escolha um cargo só", "pra qual cargo você serve", "os cargos que pagam melhor"), não a
vaga (decisão da Tamyres em 01/12/2026). "Vaga" fica para o ato de se candidatar ("mandar
currículo pra tudo quanto é vaga") e para a objeção do avatar ("as vagas pagam mal").

## Modelar um anúncio específico de concorrente

Quando pedirem para modelar um anúncio pelo ID da Biblioteca de Anúncios:

1. Puxe a transcrição completa daquele anúncio (dataset da busca ou nova coleta).
2. Siga o script do concorrente bloco por bloco, na mesma ordem, trocando só o conteúdo do nicho.
   Monte a tabela "concorrente x AEN" no topo. Quanto mais parecido com o original, melhor.
3. A prova de contraste vira cena na tela: dois perfis do LinkedIn do mesmo aluno (antes e
   depois), com o resultado de cada um, seguidos do que a pessoa não precisou fazer: "Sem ficar
   enchendo o perfil de palavras-chave... sem ficar entrando no LinkedIn toda semana... e
   principalmente sem pagar o LinkedIn Premium, que pra muita gente é jogar dinheiro fora."
4. Jargão do concorrente ("engenharia reversa") vira linguagem falada: "mostrar o que essas
   pessoas fizeram de diferente... pra você copiar e adaptar pra sua carreira". Evite "desmontar
   o caminho".
5. Formato série: "No episódio de hoje, eu vou te mostrar como [nome] conseguiu emprego mesmo
   [objeção], [objeção]...". O "hoje" ligado ao episódio pode ficar.
6. A promessa de tempo do original fica sempre ("Nos próximos 30 segundos..."), mesmo que o vídeo
   saia mais longo (decisão de 01/12/2026). Uma construção que fere a regra 6 ("Pare de...") pode
   ficar quando é a estrutura do original: perguntar na revisão.
7. Fica de fora do original: números de seguidores ou views, motivo inventado para liberar a
   aula e âncora de calendário.
8. A copy vai para `claude/banco-de-ideias-copys.md` sem código nem AD até a aprovação.

## Nomenclatura dos criativos

Formato: `codinome-V{x}/W{x}-C{x}/I{x}-F{x}-P{x}-E{x}-A{x}-S{x}/G{x}-H{x}-L{x}-M{x}`,
precedido de `AD####`. A tabela completa de cada letra está em
`playbook-de-criacao-de-criativos.md`, seção 5.

**Cada gancho é um anúncio próprio, com número AD próprio e V próprio.** Um corpo com três
ganchos são três ADs e três Vs. Referência real na conta: `AD1079 | linkedinnotvagas-V11/...-G3`,
`AD1080 | ...-V12/...-G2`, `AD1081 | ...-V13/...-G1`.

- O V é contador por codinome ao longo da vida da copy e sobe a cada variação, de gancho
  inclusive. Codinome novo começa em V1.
- **Nunca entregue um nome publicável com marcador** do tipo `G{1,2,3}`. Emita um código
  por entregável.
- A numeração AD continua do último publicado **daquela conta** (são contadores separados
  por conta, não compartilhados).
- **O número AD é emitido na aprovação da copy** (decisão de 30/11/2026). Na revisão, entregue
  o código sem o AD. Quando a copy for aprovada, confira o maior AD daquela conta na Meta
  e o maior AD já emitido no doc "Script Vídeo Ads AEN" naquele momento, e emita os números AD
  a partir do maior dos dois, ao levar a copy aprovada para os docs. A edição e a
  publicação já recebem o código completo.
- A lista de mecanismos está no `playbook-de-criacao-de-criativos.md`, seção 5, que é a fonte
  oficial da nomenclatura (decisão de 30/11/2026). De M1 a M12 todos estão ocupados (M8 Sinuca,
  M11 Enxugandogelo). Mecanismo novo começa no M13, depois de conferir o Google Doc original
  e a conta. O doc antigo "Explicação do funil para IA" não vale mais.
- **Antes de criar qualquer código novo, confira o playbook E o uso real na plataforma.**
  A tabela documentada já esteve desatualizada e criar código ocupado é erro caro.
- O W é o número `vw` da sala de webinário de destino.
- Copy escrita por IA é C4, que só existe a partir de 16/10/2026.

## Fase 3, o que checar na remessa inteira

- **Conflito de metáfora.** A mesma palavra não pode ser herói em um criativo e vilão em
  outro rodando ao mesmo tempo para o mesmo público.
- **Pares casados.** Para o teste ser legível, o par de corpos só pode variar na única
  coisa testada. Se variar mecanismo, ângulo e apresentador juntos, nenhum resultado é
  interpretável.
- **Dor contra desejo.** Verifique se a remessa tem só corpos puxados por dor; o ângulo de
  desejo muda o avatar que a Meta busca e vale ter no teste.

## Roteiro de edição (sempre junto da copy)

Toda copy sai com o roteiro de edição do vídeo, escrito junto e revisado junto (decisão da Tamyres
em 02/12/2026). Ele usa o vocabulário da skill `editar-video-ad-aen`, para a edição ler direto.

**Cabeçalho:** formato (código F e nome), 1080x1920, apresentador (P1 gravação ou P2 Marco no
HeyGen), nível de movimento (N3 por padrão), gancho visual (G), duração total estimada e a
**tarja de abertura de cada anúncio** (uma por gancho).

**Uma linha por cena:** `Cena N (início a fim)`, o trecho da fala, o tipo de tela e o que aparece,
A tarja da cena e a altura da legenda. Tipos de tela: Marco em tela cheia (legenda 1248), tela
dividida 50/50 com o apoio em cima (872), painel de ranking ou de passos (898), depoimento em
tela cheia ou cartão horizontal (1500, com faixa escura), CTA com a pílula "SAIBA MAIS ↓".

**Tempos:** estimar pela contagem de palavras (cerca de 2,5 palavras por segundo na narração do
Marco). São estimativa; a edição acerta pelo áudio.

**Tarja:** abre com a tarja do gancho e **pode mudar ao longo do vídeo quando a copy pedir**, por
exemplo uma tarja por passo numa copy de lista ("1. PARE DE MANDAR CURRÍCULO PRA TUDO"). Dizer em
que cena ela muda e em que cena volta para a de abertura.

**Regras da cena:**
- Depoimento de aluno entra com o vídeo dele, com nome no rodapé; sem selo de número.
- Marca de produto (LinkedIn Premium, ChatGPT) aparece como texto, sem logo.
- Apoio visual só do que existe (pasta Hooks, vídeo de configurações do LinkedIn, prints do
  acervo) ou do que dá para fazer no padrão da casa (currículo ou print fictício, sem nome real).
- Tela dividida longa não passa de cerca de 19s.

**Fecho:** a lista "Separar antes de editar", com os ids dos vídeos e prints e o que cortar de
cada um (área, data, cargo novo).

**Onde vai:** no banco de ideias, logo depois do corpo (na revisão), e, na aprovação, no doc
"Script Vídeo Ads AEN" como seção "Roteiro de edição (para o Marco conferir e pedir ajustes)",
entre o corpo e a "Observação de gravação". O Marco pode pedir ajustes ali; o projeto acompanha.

## Marcação de áudio no roteiro

Decisão de 04/12/2026. O roteiro sai com a direção de voz marcada, para a edição e para a voz
sintética lerem direto.

**Dois tipos de colchete, nunca misturados:**

| Colchete | Exemplo | O que é | Vai para a voz sintética? |
|---|---|---|---|
| MAIÚSCULA, português | `[TELA DIVIDIDA: PERFIL DO LINKEDIN]` | marcação de edição, é imagem | **Não.** Tirar antes de gerar, senão é lido em voz alta |
| minúscula, inglês | `[confident]`, `[emphatic]`, `[curious]` | direção de voz | **Sim.** O modelo lê como instrução e não fala |

**Dosagem: no máximo três por corpo**, nos pontos de virada — a abertura (o gancho), a virada do
mecanismo e a pergunta direta ao espectador. Uma marcação por frase deixa a entrega instável entre
as takes e tira a constância que faz a voz soar como pessoa.

**Para intensidade, prefira pontuação a marcação.** Reticências para o respiro antes da virada
("...para tudo que aparece... você tá deixando de lado"); ponto final no lugar de dois-pontos para
isolar a pergunta, que assim ganha inflexão de pergunta de verdade.

**Antes de mandar para a voz sintética:**
1. Tire as marcações de edição em maiúscula.
2. Tire a fala de outras pessoas: depoimento de aluno é outra voz e não entra.
3. Escreva número por extenso ("mil e oitenta e sete", não "1087"). É onde a voz sintética mais
   erra, e costuma cair justo na frase de autoridade.

**Setup em uso:** ElevenLabs, modelo `eleven_v4` (é o que lê marcação inline), voz **Marco AEN 1**
(`rqgcGRR3GqAgLQy6zxz0`). Para testar voz, gere só o gancho: é onde ela carrega sozinha, sem tela
dividida, sem depoimento e sem música. Se passar no gancho, passa no corpo.

## Fase 4, como entregar

Um anúncio por vez: corpo completo, e pare para revisão antes do próximo. Ajustes aparecem
no primeiro e é mais barato aplicá-los antes de replicar o padrão.

No corpo, marcação de edição na mesma linha da fala que ela acompanha:
`[TELA DIVIDIDA: PERFIL DO LINKEDIN] Agora olha como funciona do outro lado.`

Confira cada corpo contra os elementos obrigatórios da seção 8 da Bíblia antes de
entregar. Conferir depois de escrever acha o que falta; confiar na memória não acha.

## Quando a copy for aprovada

Sempre, na mesma hora, sem esperar outro pedido:

1. Emitir os números AD a partir do maior AD entre a conta da Meta **e** o doc "Script Vídeo Ads AEN"
   (ADs emitidos e ainda não publicados só aparecem no doc).
2. Montar um código completo por gancho (V1, V2... no codinome novo).
3. **Levar o roteiro para o Google Doc "Script Vídeo Ads AEN"** (`1VGm-HacACVKAeuUoXXQeieXKzUNFyAWuR3rfY3Vtt6A`),
   antes da seção "Roteiros já gravados (arquivo)", no formato das seções que já estão lá:
   título com o codinome, uma linha por AD com código e tarja, "Aberturas (gravar cada uma
   separada)", "Roteiro (corpo comum, gravar uma vez)" e "Observação de gravação".
   Ler o doc antes de escrever e usar o `requiredRevisionId` da leitura.
4. Marcar a copy como aprovada no `claude/banco-de-ideias-copys.md`, com os ADs.
5. Atualizar a esteira (`claude/esteira-ads.md` e a planilha espelho): status `aguardando gravação`.

## Fase 5 — aprender com a revisão do Aen

Quando o Aen revisar os roteiros no documento de gravação:

1. Compare a versão revisada com a que você entregou, parágrafo por parágrafo.
2. Separe o que é correção pontual do que é **critério repetido em lugares diferentes**.
   Só o que repete vira regra.
3. Escreva as regras na seção 12 da Bíblia, e o que for critério de veiculação na seção 8,
   que é a lista de elementos obrigatórios.
4. Sincronize os arquivos do projeto a partir do doc revisado.
5. Diga ao Aen quais inconsistências sobraram da revisão dele, sem corrigir por conta
   própria o que está no texto que ele revisou.

Não presuma o motivo de uma edição. Uma troca de palavra pode ser estilo ou pode ser regra
de segmentação; se não estiver claro, pergunte qual era a intenção.

## Produção

Acervo de ganchos: **G1** currículo queimando, **G2** crazy, **G3** carteira de trabalho /
tela do LinkedIn, **G14** mensagem de recrutadora chegando. O gancho entra por cima da
primeira fala, no padrão Parte 2, e não tem fala própria, salvo abertura alternativa
anotada no roteiro.

Apresentador padrão: Marco (P1). Depoimentos reutilizáveis: Patrícia (15 entrevistas em 12
dias), Heleni (52 anos, duas empresas), Jair (três empresas na mesma semana), Fabiano (não
sabia usar o LinkedIn), Gilmar e Mariana (multinacional e vaga nos EUA), e o print da
mensagem da recrutadora Fernanda. Confirme com o Aen se existe clipe isolado utilizável
antes de prometer um depoimento no roteiro.