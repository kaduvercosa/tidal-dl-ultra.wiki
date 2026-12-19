# Download e qualidade

O `tidal-dl` baixa álbuns, faixas, playlists, discografias de artistas e vídeos musicais a partir de links do Tidal ou de arquivos `.txt` com uma URL por linha. Para a lista completa de comandos, consulte [[Comandos]]. Para nomes e pastas, veja [[Configuração]].

```sh
tidal-dl dl https://tidal.com/browse/album/123456
tidal-dl dl https://tidal.com/browse/track/123456 -q 2
tidal-dl dl https://tidal.com/browse/playlist/UUID
tidal-dl dl https://tidal.com/browse/artist/123 --eps
tidal-dl dl lista.txt --dry-run
```

`--dry-run` consulta e lista o que seria feito sem baixar, gravar arquivos nem executar hooks. Em downloads em lote, um item que falha não impede o processamento dos seguintes; o resultado e o código de saída indicam falhas.

## Destino, escrita e fallback

Cada download tenta primeiro o destino configurado/fornecido. Diretórios ausentes que possam ser criados são criados e usados; a queda para fallback só ocorre depois que criar ou testar escrita no destino falha. O fallback é por operação e por tipo de mídia: usa `default_download_folder()` do projeto para áudio e `default_video_folder()` para vídeo, sem inventar um caminho fixo nem alterar o valor original de `config.ini`. O aviso informa o local indisponível, o motivo e o caminho efetivo. Artefatos que pertencem ao download (capa, letra, sentinela, relatórios, playlist e sidecar de vídeo) permanecem junto à mídia no fallback. Credenciais, bancos, configuração e demais dados de perfil independentes não são movidos. Se o default também falhar, o programa mostra erro explícito.

No a-Shell/iOS, `directory`/`video_directory` em iCloud Drive ou outra pasta externa são tentados normalmente. Se iCloud estiver indisponível ou sem acesso, a mídia é gravada em `~/Documents/TidalDownloads` (áudio) ou `~/Documents/TIDAL Vídeos` (vídeo), com aviso. Nos demais sistemas, valem os defaults runtime existentes no projeto (`TidalDownloads` para áudio e `TIDAL Vídeos` para vídeo, relativos ao diretório de trabalho); a implementação usa as funções de default, não paths fixados separadamente.

## Níveis de áudio

| `-q` | Tier solicitado | Saída típica |
|---|---|---|
| `0` | Low | AAC 96 kbps |
| `1` | High | AAC 320 kbps |
| `2` | Lossless | FLAC 16-bit/44,1 kHz |
| `3` | Hi-Res legado | FLAC com taxa por faixa |
| `4` | Hi-Res Lossless | FLAC 24-bit com taxa por faixa |

O padrão do projeto é `4`. A disponibilidade depende da assinatura, do conteúdo, da conta e da região. `tidal-dl user` mostra o plano e a qualidade máxima informada para a conta. O tier pedido não garante que todas as faixas tenham a mesma qualidade: o programa mede/consulta a qualidade entregue e apresenta o resultado real por faixa. Conteúdo Dolby Atmos reconhecido pelo serviço é identificado à parte; Atmos não é rotulado como PCM 16/44,1.

Por padrão, o fallback desce de nível somente quando o serviço informa que o tier solicitado não está disponível. Erros de rede, autenticação, limite de requisições ou manifesto inválido não são convertidos em fallback silencioso. Use `--no-fallback` para falhar em vez de baixar qualidade inferior. A flag antiga `no_fallback` continua sendo lida como compatibilidade.

## Formatos e remux

O áudio lossless comum é salvo em FLAC. AAC é entregue conforme o tier solicitado. Para Hi-Res via DASH, o Tidal fornece FLAC em MP4 fragmentado; o remux Python do projeto junta os fragmentos sem re-encode e sem exigir FFmpeg. `--remux auto` usa Python e FFmpeg como alternativa quando disponível; também existem `python`, `ffmpeg` e `none`. `none` mantém o contêiner recebido em vez de converter para FLAC. O modo efetivo e eventuais limitações aparecem no resumo.

FFmpeg é opcional para baixar e remuxar áudio. É necessário para alguns recursos adicionais, como `inspect --completo`, verificação integral após o download e cálculo retroativo de ReplayGain. Consulte [[Instalação]] para extras.

## Execução, rede e progresso

- `--max-workers N` (`--concurrency N`) controla faixas simultâneas. Padrão `3`; `1` baixa sequencialmente e exibe a barra/árvore ao vivo. O intervalo `--delay SEGUNDOS` força o modo sequencial.
- Com mais de um worker, o pipeline pode baixar uma faixa enquanto processa outra. `--no-pipeline` desativa esse comportamento. `--adaptive-workers` reduz concorrência após falhas de rede e a aumenta gradualmente após sucessos, sem passar do máximo configurado.
- `--segment-workers N` controla segmentos DASH em paralelo por faixa (`0` = automático). `--download-parts N` divide downloads BTS em 1–4 conexões; se o servidor não aceita `Range`, volta a uma conexão.
- `--limit-rate 2M` limita a banda total. `--proxy URL` define proxy. `--retries` é uma chave de configuração, não uma flag de download.
- `--check-storage` é o padrão: estima e verifica espaço livre antes de cada álbum. `--no-check-storage` desativa essa verificação. `--verify-download` pede ao FFmpeg que decodifique cada faixa depois do download; não é padrão.
- `--no-progress` desliga a barra. `--progress-json` emite eventos de progresso em JSON, úteis para scripts.

Downloads incompletos deixam marcadores e sentinela para retomada. A pasta recebe `[IN PROGRESS]` durante a execução e `[INCOMPLETE]` se faltam faixas; repetir o mesmo download ou usar `tidal-dl retry [PASTA]` tenta somente as faixas registradas como pendentes, sem tocar nas já baixadas. `--no-sentinel` impede esse registro e, por isso, não permite ao `retry` recuperar as pendências daquele álbum. Ver [[Biblioteca]] e [[Solução de problemas]].

## Filtros e organização do download

`dl` aceita `--since YYYY` e `--before YYYY-MM-DD` para filtrar datas de lançamento, `-b ARQUIVO` para palavras da lista negra, `--albums-only`, `--filter-label NOME`, `--smart-discography`, `--eps` e `--playlist-as-albums`. Playlists geram `.m3u8` por padrão; `--no-m3u` desliga o arquivo. Em álbuns multi-disco, o padrão cria `CD 01`, `CD 02`; `--multiple-disc-one-dir` junta os arquivos, com `--multiple-disc-track-format` para evitar colisões, e `--continuous-track-numbers` numera faixas de 1 a N mantendo tags de disco.

A pasta provisória pode ser renomeada ao fim conforme a qualidade real. Se já existir uma pasta de destino com o nome calculado, ela não é sobrescrita. O programa usa `tidal_dl.db` para deduplicação; `--no-db` desliga esse controle para a execução. `tidal-dl -p` apaga esse banco, mas não apaga mídia.

## Vídeos e API v2

Vídeos são um recurso separado, via HLS e com extra opcional `video`; detalhes e limitações em [[Vídeos]]. O opt-in `--api-v2-download` é experimental, só aceita uma URL de faixa e requer que o app Tidal tenha acesso `THIRD_PARTY`; o fluxo normal continua na API v1. Consulte [[Desenvolvimento]] antes de testar.

Áudio com DRM não é suportado nem descriptografado. Quando o serviço não fornece stream de áudio sem criptografia, o download não pode prosseguir naquele tier; consulte [[Limitações e suporte]].
