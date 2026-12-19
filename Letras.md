# Letras

A letra do Tidal é o **primeiro provedor** da cascata do [ultra-core](https://github.com/kaduvercosa/ultra-core), a mesma do qobuz-dl-ultra: LrcRed, BetterLyrics, BiniLyrics, Musixmatch, Unison, LyricsPlus, SimpMusic, LRCLIB, KuGou e Megalobiz, com tradução bilíngue opcional. Sem letra sincronizada em nenhuma fonte, a letra plana continua sendo gravada.

## Onde ficam

- Embutidas nas tags, com `LYRICS_SOURCE`, `LYRICS_LANG` e `LYRICS_BILINGUAL`.
- Em arquivo `.lrc` (quando sincronizada), com cabeçalho `[by:]`/`[la:]` e marcas normalizadas.
- O `COMMENT` registra fonte, sincronia, idioma e se é bilíngue.

## Controles

| Opção | Efeito |
|---|---|
| `--no-lyrics` | não busca letras |
| `--no-lyrics-fallback` (`lyrics_fallback = false`) | usa só a letra do próprio Tidal |
| `--provedor tidal,lrclib` | escolhe os provedores (pode repetir; `qobuz` é apelido de `tidal`) |
| `--lyrics-word-sync` | sincronia por palavra, quando a fonte oferece |
| `--no-lrc-files` / `--no-embed-lyrics` | só embutida, ou só `.lrc` |
| `only_synced_lyrics` | descarta letra plana |
| `lyrics_translation_lang` | idioma da tradução |

## Letras em arquivos que você já tem

```bash
tidal-dl lyrics ~/Music                  # completa letras em FLAC, M4A e MP3
tidal-dl lyrics ~/Music --dry-run        # simula
tidal-dl lyrics ~/Music --force          # substitui letras existentes
tidal-dl lyrics ~/Music --refazer-pausas # refaz só as pausas ♪ ♪ ♪ das letras do Tidal
tidal-dl lyrics --undo                   # desfaz (letra embutida e .lrc); --undo-list lista
tidal-dl watch ~/Music                   # injeta letras em arquivos novos que aparecerem
```

Ordem de busca: primeiro a letra do próprio Tidal (pelo `TIDALTRACKID` gravado, com login), depois a cascata do ultra-core respeitando `lyrics_providers` e a tradução. Sem login, roda só a cascata. O comando aceita `--max-workers N` (máximo efetivo 3), `--resume`/`--incremental` e `--proxy`.

## Pausas instrumentais

Trechos instrumentais longos ganham uma linha `♪ ♪ ♪`, com a mesma regra do qobuz-dl-ultra: marcador explícito na letra e silêncio de 3 segundos ou mais.
