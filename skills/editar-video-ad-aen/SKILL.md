---
name: "editar-video-ad-aen"
description: "Editar um anúncio do AEN com o Marco ou a Sharon, a partir do código do ad ou do nome do roteiro (ex.: indicacaosemqi). Usar quando pedirem para editar vídeo de anúncio, montar ad, gerar a narração e o avatar, cortar gravação ou produzir criativo de vídeo."
---

# Edição de vídeo de anúncio do AEN

Transforma um roteiro em anúncios verticais e grava cada um na pasta do ad no Drive. A narração e a imagem do apresentador são geradas; gravação bruta só quando o Aen mandar.

Validado ponta a ponta em 30 anúncios de 10 roteiros (AD1108 a AD1137), produzidos em 20 e 21/10/2026.

**Um roteiro gera vários ads, um por gancho. Produzir e subir todos, não apenas um.**

**Diário visual.** Se a linha "Diário visual" no topo de `claude/esteira-ads.md` disser `ligado`, escrever cada passo da edição (com mini-prints do bruto, do corte e dos stills) no Google Doc "Esteira de ads AEN ao vivo", seguindo a seção "Diário visual no Google Doc" da skill `esteira-ads-aen`, mesmo quando a edição for chamada fora da rodada.

## Palco ao vivo

A página "Palco da esteira de ads" (slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`) mostra este trabalho em tempo real. Escrever nela a cada pequeno passo, do jeito descrito na seção "Painel ao vivo" da skill `esteira-ads-aen` (`mcp__claude-artifacts__db_write`, uma escrita por vez): `merge` do `passo` em `rodada/atual` e um documento novo em `eventos/<AAAAMMDD-HHMMSS>` com `ts`, `skill`, `ad`, `msg`, `tipo`, `rodada`, `acao` e `dados`. Quando a skill for chamada fora de uma rodada da esteira, abrir `rodada/atual` no início (`estado: "rodando"`) e fechar no fim (`estado: "ociosa"`, `fim`, `resumo`).

Gravar o conteúdo real e inteiro em `dados`; o palco encena aos poucos. Nada de token, chave, link assinado ou dado pessoal de aluno. Se uma escrita falhar, seguir o trabalho e avisar no fim: o palco nunca segura a edição.

| acao | dados | quando |
|---|---|---|
| `edicao.insumos` | `apresentador`, `voz`, `avatar`, `roteiro`, `ganchos` (número), `depoimentos: [nome do arquivo]` | etapa 1, ao localizar os insumos |
| `edicao.narracao` | `dur`, `lufs`, `variacoes`, `arquivo` | quando o áudio do ElevenLabs estiver escolhido |
| `edicao.avatar` | `look`, `aspecto`, `arquivo` | quando o vídeo do HeyGen ficar pronto (ou o bruto do Marco for lido) |
| `edicao.transcricao` | `palavras` | etapa 2, ao terminar a transcrição |
| `edicao.decupagem` | `dur` (duração final), `dur_bruto`, `pausa`, `cortes: [[ini, fim], ...]` na linha do tempo final | etapa 3 |
| `edicao.corte` | `lufs`, `pico` | etapa 4, com os valores medidos |
| `edicao.camadas` | `tarjas: [{ini, fim, texto}]`, `apoios: [{ini, fim, tipo, nome}]`, `legendas` | etapa 5, ao fechar os JSON das camadas |
| `edicao.ganchos` | `variacoes: [{ad, clipe, dur}]` | etapa 8 |
| `edicao.render` | `bloco`, `total`, `ad` | etapa 9, um evento a cada bloco que termina |
| `edicao.verificacao` | `quadros: [{rotulo, ok}]` | etapa 10, depois da folha de contato |
| `edicao.entrega` | `arquivo`, `tamanho_mb` | etapa 12, depois de conferir o arquivo no Drive; `tipo: move` |

Em `edicao.camadas`, `legendas` é uma lista `[{ini, fim, texto}]` agrupada de 3 em 3 palavras e com no máximo 80 itens, ou só o número de legendas quando o roteiro for longo. `tipo` do apoio: `gancho`, `tela dividida`, `print` ou `ranking`. Os eventos são pequenos; mesmo assim, valem as regras de economia de contexto desta skill: montar o `dados` por script a partir dos JSON que já existem, sem trazer os arquivos para a conversa.

## Voz e avatar: padrão desde 07/12/2026

**Todo ad sai com voz do ElevenLabs e avatar no HeyGen.** Decisão do Aen em 07/12/2026, depois do teste no AD1176 ("o áudio do ElevenLabs ficou excelente"). Não esperar gravação: o áudio sai do texto do roteiro. Se o Aen mandar uma gravação ou narração, usar a gravação, que manda sobre o padrão.

**Quem apresenta define o par de voz e avatar. Nunca misturar os dois pares.**

| Apresentador | Voz no ElevenLabs | Look no HeyGen | Código P |
|---|---|---|---|
| Marco | **Marco AEN 1** (`rqgcGRR3GqAgLQy6zxz0`) | **Marco 01** (`7dbd66b26c1d45b69fe0e652456be175`) | P2, Avatar Marco |
| Sharon | **Rita 01** (`JnjlFYc6P8rmQwskii4l`) | **Sharon** (`00aad89dc66b4c7f860ad143c83ccade`) | P6, Avatar Sharon |

O roteiro diz quem apresenta. Na dúvida, perguntar: trocar o apresentador muda o código do criativo e a leitura do teste. P1 e P5 são as pessoas gravadas de verdade; P2 e P6 são os avatares.

**Duas armadilhas da Sharon**, conferidas em 07/12/2026:

- A voz dela **se chama "Rita 01"**, não "Sharon". Buscar "Sharon" no ElevenLabs não acha nada, e buscar "Rita" devolve também uma "Rita- Friendly + lively", que é espanhola e da biblioteca pública. Ir pelo ID e conferir que a descrição diz "Voz da Sharon".
- O look da Sharon no HeyGen traz uma **voz padrão própria** (`b0f74eafe5ca4b68b5117166d4fb4408`), que não é a Rita 01. Gerar sem passar o mp3 explicitamente entrega a voz errada.

**Por que o par da Sharon importa:** a agenda de gravação dela é o gargalo da fila de testes, e boa parte das vagas do Tipo 1 depende só disso. Com o avatar, um roteiro dela sai sem gravação.

**O que ainda não foi medido:** até 07/12/2026 nenhum ad foi produzido com o par da Sharon. Os números desta seção (custo por take, LUFS da narração, tempo de geração no HeyGen) vieram das rodadas do Marco. Medir de novo na primeira leva dela e corrigir aqui, em vez de assumir que são iguais.

1. **Texto.** Do doc de scripts: as aberturas, cada uma num parágrafo e na ordem dos ADs, e depois o corpo. Tirar tudo entre colchetes e os trechos de depoimento, que entram com o vídeo do aluno. Manter as reticências do roteiro, que viram pausa. Escrever por extenso o que pode sair errado: "mil" no lugar de "1.000", "setenta e dois por cento" no lugar de "72%".
2. **Áudio.** `mcp__ElevenLabs__creative_list_voices` para confirmar pela busca o `voice_id` do apresentador da tabela, não de cabeça. `creative_generate_speech` com `model_id="eleven_v4"` e as 2 variações padrão; o Aen escolhe o take. Custo medido com a voz do Marco: cerca de US$ 0,46 por take de 2min27s. Baixar a `content_url` direto no servidor com curl.
3. **Avatar.** Subir o mp3 escolhido com `mcp__HeyGen__create_asset_upload_batch` (PUT pelo servidor, depois `complete_asset_batch`) e gerar com `create_video_from_avatar`: o look do apresentador na tabela, `aspectRatio 9:16`, `resolution 1080p`. Levou cerca de 11 minutos para 2min27s. Esperar com `send_later`; enquanto isso, transcrever e montar o `config.json`.
4. **Edição.** O áudio e o vídeo do HeyGen começam juntos: `heygen_offset: 0`, `narracao: narracao.mp3`. O ElevenLabs não deixa pausa longa (nenhuma passou de 0,55 s no teste), então **não aparar pausas**: os cortes servem só para separar as aberturas e para encaixar os depoimentos, no vão entre a última palavra de uma frase e a primeira da seguinte. O vídeo do HeyGen sai uns 0,1 s mais curto que o áudio; não atrapalha.
5. **Volume.** O áudio do ElevenLabs vem perto de -18 LUFS. Medir a narração de verdade e calcular o `ganho_db` de cada depoimento contra ela (narração menos depoimento), não contra os -16,9 da gravação do Marco.
6. **Legenda.** A transcrição de voz sintética erra pouco, mas erra: "recoloca" por "recoloco", "dez" por extenso, "chat GPT" separado, o "%" como palavra solta e um "que" fantasma de duração zero. Corrigir no `corr` contra o roteiro.
7. **Código.** O P da tabela, conforme quem apresenta.

## Antes de começar: uma conversa por roteiro

**Rodar um roteiro por sessão.** A remessa de 10 roteiros foi feita numa conversa só, com 714 turnos, e custou 44 milhões de tokens equivalentes. Medido no próprio registro: **70% disso foi releitura do contexto**, porque cada turno relê a conversa inteira e ela chegou a 430 mil tokens. O conteúdo de ferramenta somou menos de 10 MB, e as 217 chamadas de terminal custaram 0,16 MB.

Um roteiro por conversa mantém o contexto perto de 60 mil tokens e corta o custo de releitura de cinco a sete vezes. O trabalho pesado de verdade, o render, não gasta token nenhum.

As outras economias, em ordem de impacto:

- **Um script único por roteiro**, que transcreve, corta, renderiza, masteriza e sobe, chamando de volta só no fim. Turno curto de "ok, seguindo" custa a releitura inteira do contexto, igual a um turno longo.
- **Um monitor por leva, não um por evento.** Foram 39 monitores rearmados e 57 notificações, cada uma pagando um turno. Nunca responder a notificação de replay de log.
- **Folha de contato para conferir**, uma imagem só com vários quadros, em vez de várias imagens grandes. Imagem foi o maior item de conteúdo da sessão.
- Se o Aen pedir acompanhamento passo a passo, dar o passo a passo **num resumo por leva**, não um turno por bloco renderizado.

## Onde editar: AWS de 16 núcleos por padrão

**Padrão: servidor com GPU na AWS.** Usar sempre. **Editar local só quando o Aen pedir com todas as letras** ("edita local", "no meu computador", "sem AWS"). Decisão de 03/12/2026: a edição no computador dele deixou a máquina tão lenta que ele não conseguiu usar enquanto renderizava. Se a AWS não estiver acessível, não cair no modo local por conta própria: avisar e perguntar.

| | AWS (padrão) | Local |
|---|---|---|
| Onde roda | **g4dn.4xlarge: 16 vCPU, 64 GB, GPU T4**, us-east-1 (padrão desde 07/12/2026) | só a pedido do Aen |
| Custo | cerca de US$ 1,20/h ligada (cerca de US$ 0,16 de máquina por ad); parada, só o disco de 100 GB | sem custo de servidor |
| Ganho medido | exportação com NVENC 2,4x mais rápida: 14,9 s contra 6,2 s em 60 s de vídeo 1080x1920 com sobreposição (02/12/2026) | referência da tabela de tempos |

### Pré-requisitos do modo AWS

- Este chat ligado ao computador do Aen pelo app desktop, com a pasta `edicao_gpu` conectada (`/Users/marcoenes/Documents/Documentos - Discovery/Claude AEN contato/edicao_gpu`, que no shell do computador fica em `$HOME/mnt/edicao_gpu`). O container do Claude não alcança o servidor por SSH: os comandos saem do computador, pelo `mcp__remote-devices__device_bash`. Sem a pasta ligada, pedir ao Aen para abrir o chat no app desktop e adicionar a pasta, ou seguir local se ele preferir.
- Na pasta: `chave-ssh/aen_gpu_ed25519` (chave SSH), `claude-edicao-gpu_accessKeys.csv` (chave do usuário IAM `claude-edicao-gpu`, que só mexe em EC2 e cotas) e `LEIA-ME.md`. Se o .csv não estiver lá, pedir ao Aen; nunca pedir para colar a chave no chat.

Fatos fixos:

- Instância `i-05807e5730cf68bc0` (`aen-edicao-gpu`), região `us-east-1`, AMI Deep Learning Base OSS Nvidia Driver (Ubuntu 22.04), usuário `ubuntu`.
- Security group `sg-05311ce9a3d944d17`: SSH liberado só para o IP do computador do Aen (186.216.254.216 em 02/12/2026).
- O IP público da instância muda a cada vez que ela liga.

### Preparar a sessão (no computador, uma vez por conversa)

O shell do computador é recriado a cada conversa. Instalar o AWS CLI se faltar, configurar a credencial a partir do .csv sem imprimir a chave e copiar a chave SSH com a permissão certa:

```bash
[ -x $HOME/bin/aws ] || (cd $HOME && curl -s "https://awscli.amazonaws.com/awscli-exe-linux-$(uname -m).zip" -o awscliv2.zip && unzip -q -o awscliv2.zip && ./aws/install -i $HOME/aws-cli -b $HOME/bin)
mkdir -p $HOME/.aws && python3 - <<'EOF'
import csv, os
src = os.path.expanduser("~/mnt/edicao_gpu/claude-edicao-gpu_accessKeys.csv")
row = next(csv.DictReader(open(src, encoding="utf-8-sig")))
p = os.path.expanduser("~/.aws/credentials")
open(p, "w").write("[default]\naws_access_key_id = %s\naws_secret_access_key = %s\n" % (row["Access key ID"].strip(), row["Secret access key"].strip()))
os.chmod(p, 0o600)
open(os.path.expanduser("~/.aws/config"), "w").write("[default]\nregion = us-east-1\noutput = json\n")
EOF
install -m 600 "$HOME/mnt/edicao_gpu/chave-ssh/aen_gpu_ed25519" $HOME/aen_gpu_key
$HOME/bin/aws sts get-caller-identity --query Arn --output text
```

Não escrever em `~/.ssh/config`: a tentativa foi bloqueada. Passar `-i $HOME/aen_gpu_key` em cada `ssh` e `scp`.

### Ligar, usar, desligar

1. Conferir o IP do computador (`curl -s https://checkip.amazonaws.com`). Se mudou, autorizar o novo no security group (`authorize-security-group-ingress --protocol tcp --port 22 --cidr <ip>/32`) e revogar o antigo.
2. `aws ec2 start-instances` numa chamada; o `wait instance-running`, a leitura do IP novo (`describe-instances --query 'Reservations[0].Instances[0].PublicIpAddress'`) e o `ssh ... 'echo ok'` repetido até responder (cerca de 1 min) em outra. Juntar tudo numa chamada só estoura os 180 s. **Anotar a hora UTC em que a partida foi aceita** (`date -u +%FT%TZ > $HOME/aws_inicio`): é o início da cobrança.
   **A máquina é sempre de 16 núcleos** (decisão do Aen em 07/12/2026). O tipo configurado é a g4dn.4xlarge e fica assim depois de parar: não voltar para a g6.xlarge.
   **Sem capacidade** (`InsufficientInstanceCapacity`, que já aconteceu com a g6.xlarge em 02/12 e com a g6.4xlarge em 07/12/2026): com a máquina parada, trocar o tipo (`modify-instance-attribute --instance-type '{"Value":"<tipo>"}'`) e tentar de novo, nesta ordem, todos com 16 vCPU e 64 GB: g4dn.4xlarge (cerca de US$ 1,20/h, GPU T4), g6.4xlarge (cerca de US$ 1,32/h, GPU L4), g5.4xlarge (cerca de US$ 1,62/h, GPU A10G). O disco fica em us-east-1b, então trocar de zona não é opção. Anotar o tipo usado (`$HOME/aws_tipo`), que define o preço do custo. Se nenhum de 16 núcleos subir, avisar o Aen e perguntar antes de usar uma máquina menor. No fim, voltar o tipo para a g4dn.4xlarge, se tiver trocado.
3. Rodar o trabalho pesado **no servidor**, com `nohup` ou `tmux` e log em arquivo. Uma chamada do `device_bash` dura no máximo 180 s, e o que fica em segundo plano no computador morre junto com ela; no servidor, `nohup` sobrevive.
4. Para esperar um render, não ficar consultando: agendar a volta com `send_later` no tempo estimado e ler o log uma vez.
5. **Ao fim da sessão de edição, sempre parar a instância** (`stop-instances`) e anotar a hora UTC do pedido (`$HOME/aws_fim`): a cobrança de computação para quando a máquina entra em `stopping`. Confirmar `stopped` em consultas separadas, não com `wait`, que estoura os 180 s. A parada de máquina com GPU já levou mais de 10 min. Nunca usar `terminate`, que apaga o disco com o ambiente montado.
6. Registrar o custo da sessão (etapa 14) e dizer ao Aen por quanto tempo a máquina ficou ligada e quanto custou.

### Ambiente no servidor

Validado em 02/12/2026: driver NVIDIA 595 e ffmpeg 4.4 do Ubuntu com `h264_nvenc` funcionando. O ffmpeg "master" do BtbN não serve: exige driver 610 ou mais novo.

**Instalado em 02/12/2026** (sessão de 5 min numa g6.2xlarge, US$ 0,08):

- Node 20.20.2, as bibliotecas de sistema do Chrome e o Chrome Headless Shell do Remotion (`npx remotion browser ensure`).
- Fontes Inter (em `~/.local/share/fonts`) e Noto Color Emoji.
- `~/aen-env` com faster-whisper e as bibliotecas cuBLAS e cuDNN do pip. **Rodar Python de transcrição sempre por `~/aen-env/whisper.sh script.py`**, que acerta o `LD_LIBRARY_PATH` dessas bibliotecas. O modelo medium já está baixado e carrega na GPU em cerca de 1 s.
- `~/aen-ads/remotion-teste`: projeto mínimo de teste; 60 quadros 1080x1920 renderizados em 4 s.
- Disco de 97 GB, com cerca de 40 GB livres depois da instalação. Seguir a regra de disco da seção "Produzir uma remessa inteira".

**Projeto Remotion pronto desde 02/12/2026** (serieemprego2) em `~/aen-ads/projeto/`: `src/index.tsx` (tarjas, legendas, tela dividida, currículo, cartões riscados, rodapé, depoimento em cartão, pílula), `montar.py` (lê `config.json` do roteiro e gera base e props por variação), `preparar.sh <pasta>` (apoios e bases com NVENC e loudness), `render.sh V1 V2 ...` (blocos de 520, `CONC=3`, master), `subir.sh V` (Supabase e URL assinada) e `apagar.sh` (limpa o bucket). Cópia do pacote no computador do Aen em `edicao_gpu/entrada/projeto.tgz`. Arquivos de cada roteiro em `~/aen-ads/<codinome>/`, com o `config.json` dele. Para disparar em segundo plano pelo ssh: `setsid nohup ... < /dev/null &`, senão a chamada fica presa.

### O que muda no fluxo, no modo AWS

- **Downloads e uploads saem do servidor**: baixar o bruto do Drive e subir para o Supabase direto de lá, com curl, sem passar pelo computador. A cópia do Supabase para o Drive continua pelo Composio.
- **Transcrição na GPU**: faster-whisper com `device="cuda", compute_type="float16"`.
- **Intermediários com NVENC** (corte base, junção de blocos): `-c:v h264_nvenc -preset p5 -cq 20`. A decodificação na GPU (`-hwaccel cuda -hwaccel_output_format cuda`) deu erro de superfícies no ffmpeg 4.4; decodificar na CPU, que já dá o ganho medido.
- **O master final continua em libx264, duas passagens a 6.000 kbps**, até um master em NVENC ser comparado lado a lado e aprovado pelo Aen.
- **Remotion** roda na CPU: blocos de 520 quadros com `CONC=8` no `render.sh` (medido na g4dn.4xlarge: cerca de 32 s por bloco). A fila de ads continua serial, um ad depois do outro.
- Para leva grande, dá para trocar o tipo com a máquina parada (`modify-instance-attribute --instance-type`), por exemplo para g6.4xlarge (16 vCPU, cerca de US$ 1,32/h na Virgínia), e voltar para g6.xlarge no fim. Perguntar ao Aen antes, porque muda o custo.
- **Por que 16 núcleos:** o render do Remotion depende só da CPU. Na g4dn.4xlarge a edição do AD1176 levou cerca de 8 minutos, contra 16 na g6.xlarge, e a máquina saiu mais barata por ad (US$ 0,16 contra US$ 0,21), porque termina na metade do tempo.

### Modo local

É o fluxo descrito no resto desta skill, no container do Claude, com os limites de 2 núcleos e 8 GB.

## Quanto tempo cada coisa leva

Modo local, medido no container de 2 núcleos, com nada mais rodando ao lado:

| Etapa | Tempo |
|---|---|
| Transcrição (faster-whisper medium, 2 min de áudio) | 3 a 5 min |
| Corte base com conversão de cor e loudness | 4 a 6 min |
| Bundle do Remotion | ~3 min |
| `remotion still` de um quadro | segundos |
| Render + master + prévia de um ad de 93s | **~18 min** |
| Upload Supabase + cópia para o Drive, por ad | ~30 s |

Ou seja, uma leva de três ganchos sai em menos de uma hora de render.

**AWS x computador do Aen, medido no AD1176 (serieemprego2, 2min35s, 4.643 quadros):**

| Etapa | AWS g6.xlarge (02/12) | VM do app no Mac, 4 núcleos arm64, 3 GB (03/12) |
|---|---|---|
| Transcrição da narração (3min54s) | ~2 min com a carga do modelo (GPU) | ~4min50s estimado (60 s de áudio em 74 s, CPU) |
| Base (corte, cor, loudness) | ~1 min (NVENC) | 74 s (libx264 veryfast) |
| Bundle | 40 s | 11 s |
| Render + master | 14min23s (render em blocos de 520, concorrência 3) | 10min44s de render (blocos de 300, concorrência 2) + 3min13s de master |
| Custo | US$ 0,27 por ad | zero |

**g4dn.4xlarge, 16 núcleos (07/12/2026), mesmo AD1176 com a voz do ElevenLabs (2min43s, 4.877 quadros):** transcrição de dois takes de 2min27s em 34 s; base em 56 s; bundle em 9 s; render em 5min21s (blocos de 520, `CONC=8`); master em 1min39s. **Edição completa em cerca de 8 minutos**, contra cerca de 16 na g6.xlarge. É o padrão.

O render do Remotion é CPU e saiu igual ou mais rápido no Mac. A GPU da AWS só ganha na transcrição e no corte com NVENC. O que pesa contra o local: na VM cada comando dura no máximo 180 s e nada sobrevive em segundo plano, então o render vai em blocos de 300 quadros, uma chamada por vez, com o Claude acompanhando (mais turnos, mais tokens). Também só cabe um ad por vez (3 GB de memória, 9,8 GB de disco). Concorrência 4 travou; o primeiro bloco precisa de `--timeout=120000`. A AWS roda a leva inteira sozinha com `nohup`. Os números muito maiores da primeira remessa vieram de rodar coisas em paralelo e de refazer o que quebrou, não do render em si.

## Insumos

| Insumo | Onde |
|---|---|
| Pasta mãe dos ads | Drive `1QJrHmms28i4Z9jub1nC2krzkx5Lk-CnB` |
| Arquivos do ad | subpasta com o nome do ad |
| Áudio do ad | gerado no ElevenLabs a partir do roteiro, com a voz do apresentador (seção "Voz e avatar"); gravação `<nome-do-ad>-bruto.MOV` ou narração só quando o Aen mandar |
| Scripts | Docs `1VGm-HacACVKAeuUoXXQeieXKzUNFyAWuR3rfY3Vtt6A`, seção por código |
| Vídeos de apoio | pasta Hooks `11pNudL6y9ZdBYE0tGWVWSfmLQtvddIqi` |
| **Clipes de gancho** | **o Aen fornece; pedir os que faltarem** |

Baixar com `curl -sL "https://drive.usercontent.google.com/download?id=<ID>&export=download&confirm=t"`. Os arquivos precisam estar compartilhados por link. Se o download vier como HTML de login, pedir ao usuário que ajuste a permissão.

O doc de scripts é grande demais para ler de uma vez. Extrair o texto com `mcp__Google_Docs__read_doc`, salvar em arquivo e procurar a seção pelo nome do roteiro.

### Acervo de depoimentos já preparado

| Depoimento | Formato | Marca-texto |
|---|---|---|
| Heleni | e-mail, vertical | já embutido na imagem |
| Jair | e-mail, vertical | já embutido na imagem |
| Patrícia | e-mail, vertical | já embutido na imagem |
| Mariana | e-mail, vertical, **refeito no padrão da casa** | já embutido |
| Fabiano | WhatsApp, **tema escuro**, vertical | não embutido |
| Fernanda (mensagem de recrutadora) | horizontal | não embutido |
| Junior Urgelmar | **mensagem do Facebook, horizontal** | já embutido, em verde |

## Achar um depoimento citado pelo nome

O copy cita o aluno pelo primeiro nome e muitas vezes o arquivo não existe com esse nome. Ordem de busca que funcionou:

1. Buscar o nome no Drive, por nome de arquivo e por texto.
2. Buscar **uma frase distintiva da afirmação**, não o nome. Foi assim que o depoimento do `quempagamelhor` apareceu.
3. Ler os decks de webinário (`Webinar AENin BR 2026 of2`, `Webinar AENin ES MXN`). No deck BR os depoimentos são **imagens**, então o texto não sai na extração; no deck ES muitos estão como texto, o que serve de índice para achar o equivalente no BR.
4. Para varrer um deck, exportar para PDF (`/export/pdf`), renderizar em miniatura com `pdftoppm -r 20` e montar uma folha de contato numerada. Acha o slide numa olhada só, sem ler 90 imagens.

Para extrair o print do slide: renderizar só aquela página a 300 dpi (`pdftoppm -f N -l N -r 300`) e achar a moldura preta por contagem de pixels escuros por linha e por coluna, recortando por dentro dela. Depois reduzir para cerca de 1400 px de largura antes de pôr em `public/`.

**Cuidado com o nome.** No `quempagamelhor` o roteiro diz "Gilmar", mas o depoimento real é de **Junior Urgelmar**, no slide 41 do deck BR. "Gilmar" veio da lista de nomes usada nos prints da apresentação do México. Quando o nome falado não bate com o print, avisar o Aen e deixar ele decidir. Na primeira vez a decisão foi: manter o áudio como está, porque os nomes soam parecidos, e usar **o nome correto na legenda e no print**.

## Refazer um print no padrão da casa

Quando o depoimento existe mas está num print antigo ou de formato diferente, dá para reconstruir no padrão Heleni/Jair/Patrícia: 941x1672, Gmail no celular, Inter, destaque amarelo, três botões no rodapé.

Receita: montar um HTML e renderizar com o Chromium do Playwright (`PLAYWRIGHT_BROWSERS_PATH=/opt/pw-browsers`), viewport 941x1672, `device_scale_factor=1`. A fonte **Inter** e o **Noto Color Emoji** já estão no sistema. Usar `min-height:1672px` com `display:flex;flex-direction:column` e `margin-top:auto` no rodapé, para os botões irem para a base como no original.

**Limite importante:** reproduzir o texto do aluno **literal**, inclusive erros de digitação e emoji. E **não inventar** o que o print de origem não mostra: horário, assunto, endereço de e-mail. Deixar o campo vazio e perguntar ao Aen qual é o real. O print é prova, então detalhe inventado nele é detalhe falso.

Se a frase do aluno conflitar com uma decisão de linguagem da casa (a Mariana escreveu "os robôs funcionam", e desde 16/10 o mecanismo é sempre "inteligência artificial"), manter a frase dela e **deixar esse trecho sem marca-texto**, para o destaque não cair ali.

## Três erros a não cometer

**Rotação.** O iPhone grava o quadro deitado com metadado de rotação 90°. `ffprobe` de dimensão bruta informa 1920x1080, o que está errado: o vídeo é 1080x1920. Sempre decodificar um quadro real para confirmar.

**Cor.** O bruto é HDR (BT.2020 HLG, 10 bits, Dolby Vision); o final é SDR BT.709. Conversão direta deixa a imagem lavada. Usar:
```
zscale=t=linear:npl=100,format=gbrpf32le,zscale=p=bt709,tonemap=tonemap=hable:desat=0,zscale=t=bt709:m=bt709:r=tv,format=yuv420p
```

**Memória (modo local).** O container tem 2 núcleos e 8 GB, e o render do Remotion sozinho já usa quase tudo. **Nunca rodar transcrição (faster-whisper) nem vários ffmpeg ao mesmo tempo que um render**: estoura e o render morre com `Compositor quit with signal SIGKILL`. Um ffmpeg leve ao lado de um render é aceitável. Serializar tudo numa fila.

## Etapas

### 1. Entrada
Localizar os insumos pelo código do ad. Ler a seção correspondente do doc de scripts. **Conferir quem apresenta** e usar o par de voz e avatar da tabela da seção "Voz e avatar". **Conferir quantos ganchos o roteiro tem** e pedir ao Aen os clipes que faltarem. Conferir também quais depoimentos o roteiro cita e se estão no acervo.

### 2. Leitura do bruto
Transcrever com timestamp de palavra (faster-whisper, modelo medium, pt, `word_timestamps=True`, `vad_filter=True`, `min_silence_duration_ms=400`). Medir loudness e checar rotação e perfil de cor.

O `av` instalado não aceita `metadata_errors`. Ler o WAV com `wave` + numpy e passar um array float32.

**A transcrição às vezes degenera**: sai sem pontuação, com "LinkedIn" virando "link edinho" e com os limites de segmento no meio das frases, o que inviabiliza a decupagem por segmento. Aconteceu em 2 de 7 roteiros. Segunda passada que resolve:
```python
condition_on_previous_text=False,
initial_prompt="Transcrição em português do Brasil, com pontuação completa. "
               "Termos: LinkedIn, Gupy, Catho, Indeed, currículo, recrutador, inteligência artificial."
```

O JSON de transcrição usa chaves curtas por palavra: `w`, `s`, `e`. Conferir as chaves antes de iterar, em vez de supor `word`/`start`/`end`.

### 2b. Roteiro de edição
Desde 02/12/2026 cada roteiro no doc de scripts traz uma seção "Roteiro de edição", escrita junto
da copy: cenas com o tipo de tela, o que aparece, a tarja e a altura da legenda, e a lista do que
separar. **Ela é o guia das cenas.** Os tempos dela são estimativa; vale o áudio. Se o Marco
pediu ajuste ali, vale o ajuste. Quando uma cena pede um apoio que não existe, seguir com o
especialista em tela cheia e avisar.

### 3. Decupagem
- A fala do número e nome do ad no início é referência e **não entra**.
- Tirar silêncio do início e do fim.
- **Aparar pausas internas para 0,35s.** Guardar pausas mais longas (0,7s) antes de revelações, como o primeiro lugar de um ranking.
- Cortar hesitações isoladas ("Hum,") que o apresentador solta antes da primeira frase.
- Mapear cada seção `[entre colchetes]` do script para o tempo correspondente.

Quando o Aen pede para ir até o fim sem aprovação, não parar para validar a decupagem; registrar as decisões e reportar no fim.

**Leitura de cartela em formato ranking: decidir caso a caso.** No `rankingdaindicacao` o Marco leu a cartela e depois a frase do roteiro, então a cartela saiu. No `jatenteitudolk` ele leu só a cartela, de forma abreviada ("Quinto. Trocar a foto do perfil."), e isso **é** a fala, então ficou. Critério: se a frase do roteiro aparece logo depois, a cartela é referência e sai; se não aparece, a cartela é a fala e fica.

**Refazer só as camadas.** Quando a mudança é de legenda, print ou posição, e não de corte, o `montar.py` devolve os mesmos tempos e a base não precisa ser cortada de novo: basta trocar o JSON de legendas em `public/` e renderizar. Conferir que `dur` e os marcos saíram iguais antes de confiar nisso. Acrescentar marcos novos ao `config.json` (início e fim de cada depoimento, por exemplo) já devolve os tempos convertidos para o corte, sem conta à mão.

### 4. Corte base
Corte seco + conversão de cor + áudio. Loudness alvo **-14 LUFS**, pico ~-1 dBTP, com `highpass=f=80`. Normalizar em duas passagens (medir, depois aplicar com os valores medidos e `linear=true`). Os 10 roteiros ficaram entre -14,43 e -14,76 LUFS.

### 5. Camadas (Remotion)
Montar como composição React com props de nível e de variante. Guardar legendas, blocos e marca-texto em JSON em `public/`, para o próximo ad só trocar os dados.

**Regras fixas:**
- **Tarja** no topo, do primeiro ao último quadro. Por padrão é uma só; **quando o roteiro de edição
  pedir, ela muda de texto ao longo do vídeo** (ex.: uma tarja por passo numa copy de lista) e volta
  para a de abertura na cena indicada. Troca em corte seco, sem animação de entrada. Formato: caixas brancas arredondadas, texto preto em negrito. **Uma ou duas linhas, conforme o doc.** Nunca inventar uma segunda linha. O tamanho encolhe sozinho para caber a linha mais longa.
- **Legenda** palavra a palavra, caixa alta, branca com contorno escuro, palavra falada em caixa vermelha (#d61c1c) arredondada.
- **Tela dividida 50/50**, apoio em cima, especialista embaixo (deslocamento `top:-70` sobre 1080x1920), **sem linha branca separando**. **Repetir o apoio em laço** se ele for mais curto que a fala: o vídeo de configs do LinkedIn tem 15,1s e as telas divididas chegam a 31s.
- **Print vertical** entra em tela cheia, inteiro e centralizado, com fundo borrado da própria imagem. **Não cortar para preencher.** **Print horizontal** entra sobreposto como cartão.
- Corrigir na legenda o que a transcrição erra, conferindo contra o script.

**Alturas da legenda, por janela:**

| Situação | y |
|---|---|
| Tela cheia | 1248 (35% da base) |
| Tela dividida | 872 (na emenda) |
| Painel de ranking | 898 (na faixa escura, abaixo da última linha) |
| Depoimento em tela cheia | 1500, ou 1600 quando os destaques descem mais |

A altura do depoimento é por janela, não global: Heleni fica bem em 1500 e Jair precisa de 1600. Escolher o y olhando onde o print tem área vazia: no print refeito da Mariana o texto acaba perto de y=1180 e os botões começam em 1790, então 1500 cai no meio do branco.

**Legenda sobre print claro precisa de faixa escura.** A legenda é branca com contorno escuro, o que funciona sobre vídeo mas **some sobre o fundo branco do print de e-mail**: sobra só o contorno vazado e apenas a palavra em vermelho continua legível. Em toda janela de `legendaBaixa`, ou seja, sempre que o depoimento está em tela cheia, envolver as palavras da frase numa faixa própria: `rgba(9,12,17,0.80)`, `borderRadius: 22`, `padding: 4px 20px`, só na largura do texto. É o mesmo princípio da faixa escura do painel de ranking. Sem isso o trecho de prova social, que é justamente o que precisa ser lido, fica ilegível.

Os anúncios entregues até 21/10/2026 foram feitos antes dessa correção e ficaram com a legenda vazada sobre o print. O Aen decidiu **não refazê-los**. Vale daí para a frente.

**Cartão horizontal: a tarja vem primeiro.** O cartão sobreposto entra no terço de cima, onde a tarja já está. Com tarja de duas linhas, a caixa de baixo chega perto de y=350, então o `topo` do cartão precisa ficar a partir de **382**, ou a segunda linha cobre o nome de quem escreveu, que é metade da prova. Medir num quadro renderizado, não estimar: com `largura: 1032` e `topo: 382` o print do Urgelmar (razão 0,3043) fica inteiro e ainda sobra espaço até a legenda em 1248.

Com print em tela cheia a tarja cobre o cabeçalho do e-mail, inclusive o nome de quem escreveu. Isso é aceito e está assim em todos os ads aprovados: a legenda já diz o nome e o que importa no print é o trecho destacado. Não mexer na regra da tarja por causa disso.

### 6. Nível de movimento, padrão N3
| Nível | O que tem |
|---|---|
| N1 | Punch-in alternado (100%/104,5%) a cada corte de pausa |
| N2 | N1 + transições das camadas + zoom lento em blocos >6s |
| **N3 (padrão)** | N2 + marca-texto nos depoimentos + pílula "SAIBA MAIS ↓" no CTA |

**Marca-texto:** marcar as linhas faladas, no momento exato, linha a linha. Linhas não lidas ficam sem marcação. Quando o apresentador parafraseia, mapear pelo sentido. Posições em **fração da imagem do print**, para acompanhar o print em movimento. **Conferir quadro a quadro antes de renderizar**, é o ponto que mais erra.

**Marca-texto em print de fundo escuro.** O print do Fabiano é WhatsApp em tema escuro. O modo normal usa `mixBlendMode: multiply`, que escurece e **some** sobre fundo preto. Para esses, usar modo escuro: `rgba(255,214,0,0.30)` sem mesclagem, mais um contorno fino `0 0 0 2px rgba(255,214,0,0.22)`. Não aumentar mais a opacidade: o texto do WhatsApp é branco e some sob amarelo forte.

Quando o print já vem com destaque próprio, como o verde do print do Urgelmar, **não sobrepor o amarelo da casa**: o destaque original já é a prova e dois destaques brigam.

**Sem selo de número.** Testado e eliminado.

### 7. Painel de ranking

Para roteiros em formato ranking (`rankingdaindicacao`, `jatenteitudolk`). Referência visual: o anúncio `linkedinnotvagasranking`, que usa lista numerada preenchendo de baixo para cima com o especialista ao lado.

Adaptação para o vertical, aprovada:
- Metade de cima vira painel escuro (gradiente `#080C11` a `#141D29`) com um brilho vermelho suave no canto superior direito. Metade de baixo é o especialista, mesmo corte da tela dividida.
- As posições aparecem **todas desde o início**, as não reveladas como lacunas com barra pulsante. É isso que cria a expectativa.
- Ordem na tela: 1 em cima, última embaixo. A revelação vai de baixo para cima, terminando no primeiro lugar.
- Na revelação, a linha entra deslizando da direita com mola e uma **varredura vermelha atravessa a linha** em 0,42s.
- A linha recém-revelada fica destacada por cerca de 2s e depois volta ao normal.
- O primeiro lugar é maior, com caixa vermelha, contorno e brilho, e pode ter o texto em duas linhas.
- As linhas ocupam de y=372 a y=830 e **se redimensionam conforme a quantidade de posições** (testado com 4 e com 5).
- O painel abre e fecha com o mesmo clipPath da tela dividida. No primeiro lugar o roteiro pede que o especialista volte para o centro: fechar o painel logo depois da revelação. É a virada do vídeo.
- O painel pode entrar antes da primeira posição, já na fala que anuncia o ranking.

### 8. Variações de gancho, um ad por gancho

O doc lista um código por gancho. Produzir **todos**. Os três clipes padrão são currículo queimando, crazy e carteira de trabalho.

**Como o gancho entra:** por cima da **primeira frase do roteiro**, mudo, saindo em **corte seco** quando ela termina. Fade na saída cria fantasma sobre a imagem do especialista; não usar.

**A duração do gancho é a duração da primeira frase no corte**, não um valor fixo. Variou de 2,28s (`nenhumhumanoleu`) a 6,57s (`jatenteitudolk`). Gerar os clipes já nessa duração.

Normalizar para 1080x1920, 30 fps, **sempre mudos**:
```
scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,fps=30,format=yuv420p
```

O AD1108 é a única exceção conhecida: tem uma fala de abertura alternativa, que sai inteira com áudio, e nesse caso todos os tempos se deslocam pelo mesmo offset.

### 9. Render
O render de uma vez estoura a memória. Renderizar em **blocos de 520 quadros, `--concurrency=1 --muted`**, juntar com concat e colar o áudio da base:
```
ffmpeg -i semaudio.mp4 -i base.mp4 -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest
```

**Conferir a conta de quadros antes:** `durationInFrames = round(duracao * 30)` e o último bloco termina em `total - 1`. Passar um quadro a mais derruba a leva inteira com `frame range X-Y is not inbetween 0-Z`.

Gerar o bundle uma vez por leva (`npx remotion bundle`) e renderizar a partir dele, em vez de reempacotar a cada bloco. **Depois de mexer no código das camadas, apagar e gerar o bundle de novo**, senão o render e os quadros de conferência saem com a versão velha. São cerca de 3 minutos, então vale juntar todos os ajustes num bundle só.

O script de render deve pular o que já existe, para retomar depois de uma falha sem refazer tudo. Num **refazimento**, o contrário: apagar antes o raw, o master e a prévia do ad, senão o script pula e entrega o vídeo antigo.

Um ad de 93s leva cerca de **18 minutos** entre render, masterização em duas passagens e prévia. Dimensionar a espera por aí e esperar com um único `until` em segundo plano, que avisa uma vez quando a fila acaba.

### 10. Verificação
Extrair quadros-chave (entrada e saída do gancho, camadas, emendas de bloco, marca-texto, depoimentos, CTA) e conferir visualmente, **numa folha de contato única**. Conferir o primeiro bloco assim que ele sair, antes de os outros ads da leva terminarem: pega erro cedo.

**Antes de disparar a leva, `npx remotion still` nos quadros críticos.** Um still sai em segundos e um ad inteiro leva 18 minutos, então toda dúvida de enquadramento, posição e legibilidade se resolve em still primeiro. Os quadros que valem conferir sempre: um de cada print, um de tela dividida e o CTA.

Ao montar a folha de contato, **numerar os quadros com um contador**, não com o instante em segundos: um nome como `f2.5.png` quebra a ordenação e o script de montagem.

Na leva de ganchos, conferir **um quadro perto de 1s de cada variação**, para garantir que o clipe certo entrou no código certo. Os três masters são idênticos fora do gancho, então é a única conferência que os distingue.

Quando um detalhe fica em dúvida numa grade reduzida, recortar e ampliar a região (`crop` + `scale`) em vez de decidir pela miniatura.

Entregar prévia em 720x1280 quando houver aprovação pelo caminho; guardar o master em 1080x1920.

### 11. Nome do arquivo final
Consultar o doc de scripts e usar **todos os códigos de copy** da seção do ad:
```
AD1110-indicacaosemqi-V3/W8-C4/I1-F9-P1-E1-A1-S25/G14-H1-L4-M12.mp4
```
A barra **é aceita** em nome de arquivo no Drive (testado). Em sistema de arquivos local ela não é, então ali usar `|`.

**Se o código e o gancho não baterem, vale o código que corresponde ao gancho que o vídeo realmente usa.** É fácil pegar o número errado quando o doc lista três ads por roteiro. Na dúvida, perguntar. O mesmo vale para o P: um ad feito com o avatar é P2 ou P6, nunca P1 ou P5, que são as pessoas gravadas.

**Num refazimento, não remontar o nome do zero.** Ler o nome exato do arquivo antigo com `mcp__Google_Drive__get_file_metadata` pelo id (o campo `title`) e reusar byte a byte, para a versão nova ocupar o mesmo lugar nas planilhas e no Meta. O `mcp__Google_Drive__search_files` **não aceita `parents` na query**, então listar a pasta por ali não funciona: guardar os ids dos arquivos entregues ou pedir ao Aen.

### 12. Entrega no Drive, via Supabase

O conector do Drive exige o conteúdo embutido na chamada, o que inviabiliza vídeo. A passagem validada usa o Supabase do AEN (`mropvwucjkikuqxhmxbx`). Infra já criada: bucket privado `ads-temp` (teto de 1 GB) e quatro políticas restritas a esse bucket e ao prefixo `handoff/`. **Sem chave secreta**, usar a chave publicável lida por `mcp__Supabase__get_publishable_keys`.

Repetir para **cada** variação de gancho:

1. Gerar o master a **6.000 kbps** (duas passagens com libx264, `-movflags +faststart`).
2. Subir para `POST https://mropvwucjkikuqxhmxbx.supabase.co/storage/v1/object/ads-temp/handoff/<id>.mp4`, com `apikey` e `Authorization: Bearer`. **O nome do bucket faz parte do caminho**; esquecer dele devolve "Bucket not found", que é enganoso.
3. Assinar: `POST /storage/v1/object/sign/ads-temp/handoff/<id>.mp4` com `{"expiresIn":7200}`.
4. Copiar para o Drive com `GOOGLEDRIVE_UPLOAD_FROM_URL` (Composio). Parâmetros corretos: `source_url`, **`name`** (não `file_name`), **`parent_folder_id`** (não `parent_id`), `mime_type`. A ferramenta aceita `source_headers`, então a URL nunca precisa ser pública. No `COMPOSIO_MULTI_EXECUTE_TOOL` a lista de chamadas vai no campo **`tools`**, não `tool_executions`.
5. **Conferir que chegou e que o tamanho em bytes bate com a origem.** A resposta já traz `size`, então dá para comparar na hora.
6. Só então apagar do bucket: `DELETE /object/ads-temp` com `{"prefixes":["handoff/<id>.mp4", ...]}`, e confirmar com `POST /object/list/ads-temp` que a resposta é `[]`.

**O bucket não aceita sobrescrever arquivo** (conferido em 07/12/2026). As políticas permitem inserir e apagar, não atualizar: `x-upsert: true` devolve 400 e o PUT devolve 403 ("new row violates row-level security policy"). Para reenviar o mesmo nome com conteúdo corrigido, subir com outro nome e apagar o antigo. Cuidado com a URL assinada: assinar depois de um upload que falhou devolve uma URL válida apontando para o arquivo **velho**.

**Subir um de cada vez.** Três cópias em paralelo estouram o limite por minuto da API do Drive e as três falham com 403 `rateLimitExceeded`. Em sequência funciona, com uma falha ocasional que passa na repetição. Os uploads para o Supabase, ao contrário, podem ir em sequência rápida no mesmo comando.

O upload para o Supabase também falha de vez em quando com 502. Repetir a mesma chamada resolve.

**Nunca apagar o intermediário antes de confirmar o destino.** Se a cópia falhar, o arquivo precisa continuar no bucket para refazer. Depois de apagar, a URL assinada pode responder alguns minutos por cache de CDN.

**Refazer um ad já entregue:** subir a versão nova e **mandar a antiga para a lixeira** (`mcp__Google_Drive__trash_file`), não deixar dois arquivos de mesmo nome na pasta. A ordem importa: primeiro confirmar a nova na pasta, depois mandar a velha para a lixeira. Avisar o Aen que fez isso.

### 13. Tirar o roteiro gravado do doc de scripts

Roteiro gravado sai do doc "Script Vídeo Ads AEN" (`1VGm-HacACVKAeuUoXXQeieXKzUNFyAWuR3rfY3Vtt6A`), que fica só com o que ainda falta gravar (pedido da Tamyres em 30/11/2026). Fazer isso assim que a gravação do roteiro estiver confirmada, sem esperar a edição de todos os ganchos.

1. Ler o doc com `read_doc` (o resultado vem salvo em arquivo) e rodar o `outline` do `docs_index.py` da skill `google-workspace` para achar a seção: vai do `HEADING_2` com o codinome até o parágrafo vazio antes do próximo `HEADING_2`.
2. Numa só chamada de `update_doc`, com `writeControl.requiredRevisionId` da leitura e na ordem do maior índice para o menor:
   - inserir, no início do primeiro parágrafo da seção "Roteiros já gravados (arquivo)", uma linha no padrão: `Em DD/MM/AAAA foi apagado deste documento o roteiro <codinome> (AD#### a AD####), porque já foi gravado. Os vídeos editados estão na pasta <codinome>: <link da pasta no Drive>`;
   - apagar a seção inteira do roteiro (`deleteContentRange` do início do `HEADING_2` até o fim do parágrafo vazio que a fecha).
3. Ler de novo e conferir que o codinome só aparece na linha do arquivo e que a seção seguinte começa logo depois da introdução.

A copy completa continua no projeto (`claude/roteiros-remessa-mercado.md` ou o doc da remessa), então nada se perde. Depois, atualizar a linha dos ADs no quadro da esteira (`claude/esteira-ads.md`).

### 14. Custo de edição na planilha

Toda edição termina registrando o custo de cada ad entregue na planilha "Esteira de ads AEN: status por anúncio" (Sheet `https://claude.ai/artifact/U3PdJtrFjhS3bNKk1iFT4V`, aba `Esteira`), nas colunas criadas em 02/12/2026:

| Coluna | O que vai |
|---|---|
| J, Edição: onde | `AWS g4dn.4xlarge` (ou o tipo usado) ou `local` |
| K, Edição: máquina ligada (min) | os minutos da sessão rateados para este ad |
| L, Edição: custo (US$) | o custo da sessão rateado para este ad |

**Conta:** minutos entre `aws_inicio` e `aws_fim` vezes o preço por hora do tipo usado, dividido em partes iguais entre os ADs entregues na sessão (cada gancho conta como um ad). Uma sessão que não entregou nenhum ad (instalação, teste, leva que falhou) não entra na planilha, só no registro abaixo. O disco parado (100 GB gp3, cerca de US$ 8/mês) é custo fixo e não é rateado por ad.

**No modo local:** J `local`, K vazio, L `0`.

**Refazimento:** somar o custo novo ao que já está na linha do ad, e dizer isso ao Aen.

**Como escrever:** pelo conector Claude Docs. Antes da primeira chamada na conversa, `guide` com `topic.sheets`. Depois, `readSheets` e `readCells` da coluna A para achar a linha de cada AD, e um `writeCells` de J a L nessa linha com o `revision` da leitura como `base`. Se o AD não tiver linha, avisar o Aen em vez de criar uma: as linhas são da esteira.

**Registro completo das sessões:** acrescentar uma linha em `edicao_gpu/custo-edicao.csv` (data, início e fim em UTC, tipo, preço por hora, minutos, custo, trabalho, ADs), inclusive para as sessões que não entregaram ad. É o que permite conferir a planilha contra a fatura da AWS.

## Produzir uma remessa inteira

Para várias levas seguidas, montar ferramentas genéricas em vez de repetir comandos:

- `montar.py <pasta>`, que lê `work/transcricao.json` e `work/config.json` e gera legendas, blocos, o select do ffmpeg e os marcos de tempo já convertidos para o tempo do corte. O `config.json` tem: `fora` (segmentos que não entram), `cortes` (trechos a remover por palavra, quando o segmento mistura referência e conteúdo), `inicio` (começar um segmento mais tarde, para cortar hesitação), `especiais` (pausas mais longas), `corr` (correções de palavra por índice, `null` remove) e `marcos`.
- `corte.sh <pasta>`, que corta, converte a cor e normaliza o loudness medindo e aplicando sozinho.
- `render.sh <base> <quadros> <id...>`, que fatia em blocos, junta, cola o áudio e pula o que já existe.
- Uma fila única em shell que roda leva após leva, sempre uma por vez.

O `corr` do `montar.py` também serve para **trocar uma palavra falada errado**, como o nome Gilmar virando Urgelmar na legenda: o áudio fica, a legenda sai certa, e a troca fica registrada no config em vez de escondida num JSON editado à mão.

**Encadear fila em execução só acrescentando no fim do arquivo.** O bash lê o script por posição de byte; alterar linhas anteriores corrompe a execução. Acrescentar depois do ponto atual é seguro.

**Nunca usar `pgrep -f` ou `pkill -f` com um texto que aparece no próprio comando**: mata o shell que está rodando.

**Disco.** Cada `corte-bruto.mp4` tem cerca de 300 MB e cada raw cerca de 150 MB, e o master de 93s fica em 72 MB. Apagar o corte bruto assim que a base sai e apagar raw e master assim que o ad está confirmado no Drive. Dez roteiros enchem o disco sem isso.

Nunca ler log com barra de progresso do ffmpeg (`-stats`) direto: é uma linha só, enorme. Filtrar por marcadores próprios de início e fim.

## Erros de transcrição recorrentes

| Sai como | É |
|---|---|
| Gup, GAM, Gupi | Gupy |
| Catoo, Kato, picar | Catho |
| tuindid, Catuindy | Indeed |
| link edinho, link de | LinkedIn |
| que ir, que QI | QI |
| Eleni | Heleni |
| por RH, ver regadas | pro RH, o RH das |
| exportada | disputada |

**Conferir todo número contra o roteiro.** No `jatenteitudolk` o modelo medium entendeu "duas entrevistas" duas vezes seguidas, mas o roteiro diz 12 e o modelo **small, sem nenhuma dica**, entendeu 12 nas duas tentativas. Quando houver dúvida, recortar 5s do áudio e rodar um segundo modelo como árbitro, sem prompt. Um prompt com a resposta esperada não serve de prova.

## Erro na gravação

Só vale quando o Aen mandou uma gravação. Acontece de o apresentador trocar ou perder uma palavra que inverte o sentido. No `naoeasuaidade` o roteiro diz "você **não** perde para um candidato mais novo" e o Marco gravou "você perde", o que contradizia a frase seguinte ("você nem entra na comparação").

Procedimento: conferir o áudio com `vad_filter=False` e um segundo modelo. Se confirmar que a palavra não está lá, **cortar a frase inteira e emendar na seguinte**, quando isso devolve o sentido do roteiro, e **reportar ao Aen** oferecendo regravação. Nunca legendar uma coisa diferente do que foi falado.

**Exceção combinada:** quando o erro é só um nome próprio parecido e o print mostra o nome certo, o Aen pode optar por manter o áudio e corrigir a legenda. Foi o caso de Gilmar/Urgelmar. Perguntar antes, nunca decidir sozinho.

Com narração gerada o problema não existe: se sair errado, corrigir o texto e gerar outro take, que custa centavos.

## Roteiro sem marcação de edição

O `pareenviarcurriculos` não tem nenhum colchete, são 55 segundos direto na câmera. Decisão tomada e aprovada: especialista em tela cheia do início ao fim, entrando só com o print do depoimento citado por nome sobre a fala dele, mais a tarja, as legendas e o CTA. Não inventar tela dividida onde o roteiro não pede.

## Depoimento citado sem print disponível

Manter a fala e o especialista em tela cheia, produzir o ad normalmente e avisar o Aen que falta o print, oferecendo reentrar só naquele trecho depois. Não segurar a leva inteira por causa disso.

Quando o print aparecer, a reentrada é barata: só as camadas mudam, a base continua valendo, e a leva inteira volta em menos de uma hora.

## Escopo da tela dividida

Quando o colchete `[TELA DIVIDIDA]` cobre um trecho muito longo (chega a 50s em alguns roteiros), não esticar a tela dividida por tudo. Usar cerca de 19s, cobrindo a explicação do botão do LinkedIn, e voltar para tela cheia depois. Foi o que funcionou nos roteiros aprovados.

## Ferramentas

**Remotion** é o caminho padrão. **ffmpeg** é o plano B quando houver pressa ou volume alto. **HyperFrames não serve**: não corta vídeo, não usa o áudio original e não transcreve a fala.

## Nota

O nível de movimento é hipótese, não certeza. O material de referência do nicho é quase todo estático, e excesso de efeito pode fazer o anúncio parecer anúncio. Na dúvida entre dois níveis, subir os dois e deixar a performance decidir. O mesmo vale entre ganchos: produzir todos é justamente o teste.