# Palco da esteira de ads

Painel ao vivo que mostra, passo a passo, a skill `esteira-ads-aen` e as quatro skills que ela chama
(`busca-ads-escalados`, `escritor-de-anuncios-aen`, `editar-video-ad-aen`, `publicar-ad-meta`).

- Página: https://claude.ai/artifact/AHCZ8NwLMZvmJM6acTHyiF (slug `4b2544c3-eb90-4a6b-b7ec-c056ecf61cf8`)
- Código: `index.html`, um arquivo só, sem build.
- Dados: o banco da própria página. As skills escrevem nele; a página só lê. Ver `CONTRATO.md`.

## Como a tela funciona

- **Palco único**: um cenário por etapa. Parede de anúncios (busca), folha sendo escrita (copy),
  editor com timeline (edição), pacote sendo enviado à Meta (publicação).
- **Fila de reprodução**: cada evento é encenado aos poucos (ads um a um, copy palavra a palavra,
  clipes entrando na timeline), mesmo que a skill grave tudo de uma vez. Com fila acumulada, acelera.
- **Sempre em movimento**: sem passo novo, cada cenário tem movimento próprio (radar e inspeção de
  cards, releitura da copy, agulha percorrendo a timeline, pacotes no fio) e o rodapé mostra o pulso,
  o relógio da rodada e "último passo há mm:ss". Passado de 10 minutos sem passo, o contador fica amarelo.
- **Portão humano**: cartão amarelo com quem precisa decidir e há quanto tempo.
- **Esteira parada**: a última rodada passa em reprise, marcada como "Reprise". Sem dados, roda a
  "Demonstração" com dados de exemplo.
- **Controles**: escolher rodada para rever, velocidade 1×, 2×, 4× e a fila de anúncios por estação.

## Publicar uma mudança

Editar `index.html` e republicar no mesmo slug (ferramenta `publish_files` do conector de artifacts,
com `slug` e `base_version`). O banco e a declaração `db` são mantidos.

## Testar no computador

Abrir `index.html` direto no navegador: sem o banco, ele roda a demonstração.
