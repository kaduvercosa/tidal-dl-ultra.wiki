# Letras

A letra do Tidal é a primeira fonte da cascata de [ultra-core](https://github.com/kaduvercosa/ultra-core). Se o Tidal não fornecer letra sincronizada, pode consultar LrcRed, BetterLyrics, BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz, conforme provedores e disponibilidade. Sem letra sincronizada em nenhuma fonte, pode ser gravada letra plana, a menos que `only_synced_lyrics` esteja habilitada.

## Onde são gravadas

- Embutida nas tags de áudio, com `LYRICS_SOURCE`, `LYRICS_LANG` e `LYRICS_BILINGUAL`.
- Em `.lrc` quando há letra sincronizada e `save_lrc` está ligado; cabeçalho inclui `[by:]`/`[la:]` e tempos normalizados.
- `COMMENT` registra origem, sincronia, idioma e bilinguismo.

O formato sincronizado é por linha. `--lyrics-word-sync` pede LRC estendido por palavra **quando a fonte oferece**; muitos players ignoram esse formato. Letras e marcas podem variar conforme fonte externa.

## Controles de download

| Flag/configuração | Efeito |
|---|---|
| `--no-lyrics` / `lyrics=false` | não busca letra |
| `--no-lyrics-fallback` / `lyrics_fallback=false` | desliga cascata externa; mantém consulta Tidal |
| `--lyrics-provider tidal,lrclib` / `lyrics_providers` | limita fontes elegíveis; a ordem da cascata não muda |
| `--only-synced-lyrics` / `only_synced_lyrics=true` | descarta letra plana |
| `--no-lrc-files` / `save_lrc=false` | não cria LRC externo |
| `--no-embed-lyrics` / `embed_lyrics=false` | não embute no áudio; pode manter `.lrc` |
| `--lyrics-word-sync` / `lyrics_word_sync=true` | LRC por palavra quando disponível |
| `lyrics_translation_lang` | solicita idioma de tradução, sujeito às capacidades da fonte |

A letra sincronizada é priorizada para tags quando disponível; letra plana continua alternativa se não houver versão sincronizada, exceto em `only_synced_lyrics`. A tradução bilíngue é opcional e depende da cascata/provedor externo. Para outros controles, veja [[Comandos]] e [[Configuração]].

## Atualizar arquivos existentes

```sh
tidal-dl lyrics ~/Music --dry-run
tidal-dl lyrics ~/Music
tidal-dl lyrics ~/Music --force
tidal-dl lyrics ~/Music --refazer-pausas
tidal-dl lyrics --undo-list
tidal-dl lyrics --undo
```

`lyrics` percorre FLAC, M4A e MP3 e pode gravar tags e `.lrc`; `--dry-run` prévia, `--force` substitui letras existentes, `--undo` reverte mudanças registradas e `--undo-list` lista journals. `--resume`/`--incremental` e `--max-workers` controlam lote. Alterações em arquivos existentes são escritas no próprio áudio; faça backup se necessário. Ordem de busca: com login e `TIDALTRACKID`, tenta letra Tidal; depois consulta a cascata. Sem login, somente a cascata externa pode funcionar.

## Monitorar pasta

`tidal-dl watch [PASTA]` observa por polling e tenta acrescentar letras a arquivos novos. Roda em primeiro plano até parar com Ctrl+C; não instala serviço. No a-Shell não requer dependência extra. A regra de pausas instrumentais (`♪ ♪ ♪`) exige marcador explícito e silêncio de pelo menos 3 s. Veja [[iOS e a-Shell]] e [[Biblioteca]].
