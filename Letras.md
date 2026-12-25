# Letras

A letra do Tidal é a primeira fonte da cascata do ultra-core. Se o Tidal
não fornecer letra sincronizada, pode consultar LrcRed, BetterLyrics,
BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e
Megalobiz, conforme provedores e disponibilidade. Sem letra sincronizada
em nenhuma fonte, pode ser gravada a letra plana, a menos que
`only_synced_lyrics` esteja habilitada.

## Onde são gravadas

Desde a 0.6.1, formato e local são independentes:
`lyrics_format = lrc|ttml|ambos` ×
`lyrics_location = embutida|arquivo|ambos`, padrão `lrc + embutida`.

- LRC embutida é a principal intercalada original/tradução no mesmo
  timestamp (Neutron mostra uma abaixo da outra); o campo só da
  tradução `LYRICS-<LANG>` acompanha a LRC embutida.
- TTML é opcional: embutido em `LYRICS_TTML` e/ou sidecar `.ttml`,
  sem deslocar a principal. Sidecar `.lrc` conforme a matriz.
- `COMMENT` registra origem, sincronia, idioma e bilinguismo, e só
  nomeia campo/TTML gravados de fato (ver [[Inspect]]). Vazio nunca
  apaga valor existente.
- Legado: `lyrics_ttml=true`/`--lyrics-ttml` migra para
  `ambos/ambos`; `save_lrc`/`embed_lyrics` derivam do local;
  `lyrics_word_sync` é independente; valor inválido é erro claro.
- Vale em download direto/fila/retry/delegado, retroativos
  `lyrics`/`tags`, `organize`/sync levando `.lrc`/`.ttml`.

O formato sincronizado é por linha. `--lyrics-word-sync` pede LRC
estendido por palavra **quando a fonte oferece**; muitos players ignoram
esse formato. Letras e marcas podem variar conforme a fonte externa.

## Controles de download

| Flag/configuração | Efeito |
|---|---|
| `--no-lyrics` / `lyrics=false` | não busca letra |
| `--no-lyrics-fallback` / `lyrics_fallback=false` | desliga a cascata externa; mantém a consulta ao Tidal |
| `--lyrics-provider tidal,lrclib` / `lyrics_providers` | limita as fontes elegíveis; a ordem da cascata não muda |
| `--only-synced-lyrics` / `only_synced_lyrics=true` | descarta letra plana |
| `--lyrics-format lrc\|ttml\|ambos` / `lyrics_format` | formato da letra (padrão `lrc`) |
| `--lyrics-location embutida\|arquivo\|ambos` / `lyrics_location` | onde gravar (padrão `embutida`) |
| `--lyrics-ttml` / `lyrics_ttml=true` | legado: migra para `ambos/ambos` |
| `--no-lrc-files` / `save_lrc=false` | não cria `.lrc` externo (só esse destino) |
| `--no-embed-lyrics` / `embed_lyrics=false` | não embute no áudio; pode manter o `.lrc` |
| `--lyrics-word-sync` / `lyrics_word_sync=true` | LRC por palavra quando disponível |
| `lyrics_translation_lang` | solicita idioma de tradução, sujeito às capacidades da fonte |

A letra sincronizada é priorizada para as tags quando disponível; a plana
continua alternativa se não houver versão sincronizada, exceto com
`only_synced_lyrics`. A tradução bilíngue é opcional e depende da
cascata/provedor externo. As chaves estão em [[Configuração]] e as flags
em [[Comandos]].

## Tradução automática (opt-in, desde a 0.5.11)

Desligada por padrão (`lyrics_auto_translation=false`). Ligada, quando
nenhum provedor entrega tradução humana, o programa traduz a letra
vencedora via Google (web) e marca no COMMENT que é **tradução
automática**; tradução humana de qualquer provedor sempre vence e o
Google só entra sem ela. Não há romanização embutida.

## Atualizar arquivos existentes

```sh
tidal-dl lyrics ~/Music --dry-run
tidal-dl lyrics ~/Music
tidal-dl lyrics ~/Music --force
tidal-dl lyrics ~/Music --refazer-pausas
tidal-dl lyrics --undo-list
tidal-dl lyrics --undo
```

`lyrics` percorre FLAC, M4A e MP3 e pode gravar tags e `.lrc`; `--dry-run`
é a prévia, `--force` substitui letras existentes, `--undo` reverte
mudanças registradas e `--undo-list` lista os journals.
`--resume`/`--incremental` e `--max-workers` controlam o lote (máximo
efetivo 3, como em [[Desempenho-e-paralelismo]]). Alterações em arquivos
existentes são escritas no próprio áudio; faça backup se necessário.
Ordem de busca: com login e `TIDALTRACKID`, tenta a letra do Tidal;
depois consulta a cascata. Sem login, somente a cascata externa pode
funcionar. Valor existente nunca é apagado com vazio.

## Monitorar pasta

`tidal-dl watch [PASTA]` observa por polling e tenta acrescentar letras a
arquivos novos. Roda em primeiro plano até parar com Ctrl+C; não instala
serviço. No a-Shell não requer dependência extra. A regra de pausas
instrumentais (`♪ ♪ ♪`) exige marcador explícito e silêncio de pelo menos
3 s. Veja [[Atalho-iOS-e-perfis]] e [[Biblioteca]].
