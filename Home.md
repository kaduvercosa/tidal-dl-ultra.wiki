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

- **PyPI: 0.5.8.5** (2026-12-19), que pede `ultra-core>=0.8.2,<0.9`.
- **`master` (commit `4118930`, 2026-12-21) ainda é 0.5.8.5 no
  `__version__`**, com uma seção `[Unreleased]` grande por cima: pool com
  backpressure e pipeline rede/pós, desempenho/HLS em janela paralela
  (PR #109) e a segunda fatia de desempenho (PR #113: executores
  dedicados, janela DASH/HLS com orçamento de bytes, capa por tipo
  reutilizada por álbum com aviso único na tela, pré-checagem de
  já-existe, prefetch do próximo álbum e gravações em lote), canary sem
  conta (PR #108), autocorreção de caminho de container iOS antigo,
  `accent_color` por nome, paridade visual de config/inspect/auth,
  COMMENT destrinchado e links segmentados dentro do painel (PR #111) e
  matriz de CI Python 3.10–3.15. A master pede
  `ultra-core>=0.9.1,<0.10`.
- Não confunda "está na master" com "está no PyPI": quem instala do PyPI
  não recebe as fatias acima até a próxima publicação. Para usar a master,
  instale editável (ver [[Instalação]]).
- Pendente de confirmação no aparelho real: toque em cada segmento de link
  no iPhone/a-Shell e a autocorreção de caminho com o config antigo.
  Vídeo foi testado com manifestos HLS sintéticos, nunca contra o CDN real
  do Tidal.

## Páginas

- [[Instalação]] — por dispositivo (a-Shell, Termux, Windows, macOS,
  Linux, Docker, editável), extras e atualização
- [[Login]] — PKCE (Lossless/Hi-Res) × device (só AAC 320), token,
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
- [[Atalho-iOS-e-perfis]] — Atalho do iOS, fila e `--perfil`
- [[Hooks-e-eventos]] — eventos, webhook, ntfy, rescan e segredos
- [[Orquestrador-udl]] — comando único dos programas ultra
- [[Canary]] — vigia da API sem conta
- [[Python]] — compatibilidade 3.10–3.15
- [[Limitações-e-suporte]] — limites, estado de validação e como
  reportar problemas
- [[Solução-de-problemas]] — diagnóstico e falhas comuns
- [[Desenvolvimento]] — testes, organização do código e API v2
  experimental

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
