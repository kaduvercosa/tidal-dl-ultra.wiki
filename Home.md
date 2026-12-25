# tidal-dl-ultra

Downloader de terminal para o Tidal (Lossless/Hi-Res, vídeo musical e
`[ATMOS]` quando a conta/entrega traz esse conteúdo), irmão do
qobuz-dl-ultra, sobre o núcleo compartilhado **ultra-core**. Núcleo 100%
Python puro: instala e roda no a-Shell (iPhone/iPad), Termux, Windows,
macOS e Linux, sem compilar nada e sem ffmpeg obrigatório.

- Comandos: `tidal-dl` e `tdl` (o mesmo programa); no a-Shell também vale
  `python3 -m tidal_dl`.
- Tela inicial (sem argumentos, terminal interativo): logo em
  `accent_color`, só `v{versão}` em cinza, centralizado logo abaixo do
  logo, e painéis de sessão/comandos/primeiros passos. Sem `config.ini`,
  um comando de download abre o assistente de primeira configuração.
- Qualidade mostrada é sempre a **real do conteúdo entregue** (cabeçalho,
  árvore, resumo, tags e nome da pasta, ex.: `[FLAC 24／96]` no disco),
  nunca o teto do nível configurado. Álbum/playlist com qualidades mistas
  mostram o agregado real. Ver [[Qualidade-e-vídeo]].
- Regra das tags e do resumo: valor existente nunca é apagado com vazio;
  só é substituído por valor novo.
- Somente streams de áudio sem criptografia: stream protegido tenta a
  qualidade abaixo; não há descriptografia de áudio no projeto. Vídeo HLS
  com AES-128 é o mecanismo padrão do formato (chave no manifesto), não DRM.

## Estado: master × PyPI (honesto)

- **PyPI: 0.6.1** (2026-12-25; release `v0.6.1`), sobre
  `ultra-core>=0.10.6,<0.11`. Reúne as fatias posteriores à 0.6.0:
  mix como coleção, anel do Atalho cumulativo, progresso escalonado
  nome+etapa, buffer ordenado por item, diff do COMMENT só com slots
  alterados, warnings próprios zerados e **letras
  `lyrics_format` × `lyrics_location`** (formato `lrc|ttml|ambos`,
  local `embutida|arquivo|ambos`, padrão `lrc + embutida`, TTML
  opcional sem deslocar a principal intercalada — ver [[Letras]]).
- A `master` declara a mesma 0.6.1; docs pós-release distinguem o
  publicado do que vier depois.
- Pendências honestas: o rótulo DESTINO ainda precisa do ajuste visual
  para mostrar a pasta base; validação contra conta real e no
  iPhone/a-Shell (e em Windows/macOS/Termux reais, hoje provados nos
  runners do CI) continua pendente; e a capa animada ainda não foi
  validada em álbum real com `videoCover`. O `--so-videos` foi
  confirmado no aparelho: baixou só os vídeos, em MP4.

## Páginas

- [[Instalação]] — por dispositivo (a-Shell, Termux, Windows, macOS,
  Linux, Docker, editável), extras e atualização
- [[Login]] — PKCE (Lossless/Hi-Res) × device/QR (só AAC 320), menu
  servidor × QR deslogado, token,
  assistente inicial e primeiro download
- [[Comandos]] — todos os subcomandos, aliases, flags globais e
  específicas, códigos de saída
- [[Configuração]] — `config.ini`, chaves, precedência, formatos de
  nomes, perfis e ambiente
- [[Qualidade-e-vídeo]] — qualidade real, níveis `-q`, remux, filtros,
  vídeo HLS e Atmos
- [[Armazenamento-e-falhas-de-escrita]] — destino, fallback por runtime,
  staging e falhas locais de escrita
- [[Biblioteca]] — catálogo local, scan, favoritos, duplicatas, revisão
  e organização
- [[Sincronização-e-backups]] — playlists, favoritos, iCloud e cópias
  manuais (sem sincronização automática de nuvem)
- [[Letras]] — fontes, sincronia, tradução, retroativo e `watch`
- [[Tags-e-capas]] — tags, ReplayGain, capa Apple HQ e arquivos
  auxiliares
- [[Inspect]] — painéis, COMMENT destrinchado, links segmentados
- [[Desempenho-e-paralelismo]] — workers, pipeline, segmentos, banda
- [[Fila-única]] — fila única `udl`/Qobuz/Tidal, `adicionar`, `retry`
  e Atalho em 32 caracteres
- [[Tags-retroativas]] — `tags` agrupado por álbum, gênero posto e
  COMMENT com endereço fixo
- [[Atalho-iOS-e-perfis]] — Atalho do iOS (só o resumo total da fila em texto puro), fila e `--perfil`
- [[Hooks-e-eventos]] — eventos, webhook, ntfy, rescan e segredos
- [[Orquestrador-udl]] — comando único dos programas ultra
- [[Canary]] — vigia da API sem conta
- [[Python]] — compatibilidade 3.10–3.15
- [[Limitações-e-suporte]] — limites, estado de validação e como
  reportar problemas
- [[Solução-de-problemas]] — diagnóstico e falhas comuns
- [[Cross-platform]] — Windows, macOS, Linux, iOS/a-Shell e Termux:
  pastas nativas e diferenças por sistema
- [[Desenvolvimento]] — testes, Ruff unificado, CI (checkout v7,
  labels do Dependabot), organização do código e API v2 experimental

Projetos relacionados:
[qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra) (compartilha
formatos locais e o catálogo) e
[ultra-core](https://github.com/kaduvercosa/ultra-core) (tags, letras,
nomes e interface comuns).

Fonte de verdade do código:
[README](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/README.md),
[CHANGELOG](https://github.com/kaduvercosa/tidal-dl-ultra/blob/master/CHANGELOG.md)
e `docs/` do repositório. Esta wiki resume e organiza; em divergência,
vale o repositório. Projeto independente, sem afiliação com o Tidal; use
com a sua própria assinatura, para uso pessoal. Licença GPL-3.0.
