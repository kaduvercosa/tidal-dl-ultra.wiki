# Limitações e suporte

Esta página separa recursos implementados de integrações, possibilidades e
limites. A API do Tidal e a disponibilidade de conteúdo podem mudar; a
versão instalada e `tidal-dl <comando> -h` determinam as flags atuais. O
estado master × PyPI está na [[Home]].

## Dependências e plataforma

- Áudio normal e remux Hi-Res DASH para FLAC usam Python e não exigem
  FFmpeg. FFmpeg é opcional para remux de vídeo a MP4, decodificação
  `--verify-download`, `inspect --completo` e ReplayGain retroativo.
- Análise espectral do `inspect` requer `numpy`. Fingerprint precisa do
  extra `duplicates` **e** do `fpcalc` instalado no sistema. Vídeo
  AES-128 requer o extra `video`/`cryptography` (ver [[Instalação]]).
- O a-Shell suporta o fluxo de áudio e os Atalhos, mas não keyring e não
  cria subprocessos para hooks de comando ([[Hooks-e-eventos]]). Os hooks
  HTTP podem ser usados com rede, conforme o serviço. Limites e
  instabilidade do iOS são externos ao cliente.
- O `--so-videos` foi confirmado no aparelho real (só os vídeos, em
  MP4); o restante do caminho de vídeo usa parser/fixtures sintéticos.
  A compatibilidade com futuros manifestos/criptação do serviço não é
  garantida ([[Qualidade-e-vídeo]]).
- Windows/macOS são provados nos runners do CI
  (`tests-crossplatform.yml`; macOS só semanal/manual, fora do CI de
  PR) e o Termux por simulação em teste; uso em aparelho
  Windows/macOS/Termux real e validação contra conta real/iPhone
  continuam pendentes de confirmação.
- A capa animada opt-in (`animated_cover`, ver [[Tags-e-capas]]) ainda
  não foi validada em álbum real com `videoCover`.
- O rótulo DESTINO do terminal ainda precisa do ajuste visual para
  mostrar a pasta base (pendência visual conhecida na 0.5.11).

## APIs, conta e conteúdo

- Assinatura, território, permissões do app e disponibilidade da faixa
  limitam a qualidade. Login por código de dispositivo é somente AAC;
  para lossless/Hi-Res use PKCE ([[Login]]).
- Áudio DRM/criptografado não é descriptografado. O projeto não remove
  DRM; stream protegido tenta a qualidade abaixo.
- A API v2 é experimental, opt-in e para download de faixa individual,
  com credencial autorizada `THIRD_PARTY`; a API v1 continua sendo o
  caminho normal (ver [[Desenvolvimento]]).
- O cliente lê playlists/favoritos, mas não cria nem edita playlists na
  conta. `sync-playlist` espelha somente em pasta local
  ([[Sincronização-e-backups]]).
- A importação de playlists de terceiros trabalha com formatos/fontes
  suportados e não autentica nos serviços proprietários de forma
  automática.

## Nuvem, backups e persistência

Não há sincronização automática do diretório de músicas ou dos bancos com
iCloud/Drive, nem ferramenta de backup/restauração. Um diretório externo
escolhido no Files, que pode ser iCloud Drive, é simplesmente usado como
destino; o sistema Apple trata sua sincronização. Journals de `undo` não
são backups de áudio. Veja [[Sincronização-e-backups]].

## Reportar problemas

Execute `tidal-dl doctor --json` e consulte [[Solução-de-problemas]].
Abra uma [issue no GitHub](https://github.com/kaduvercosa/tidal-dl-ultra/issues)
com versão, sistema e diagnóstico não sensível. Nunca publique
`credentials.json`, access/refresh token, client secret, URL privada de
webhook ou dump de configuração com segredos. O software é independente,
sem afiliação com o Tidal, e deve ser usado conforme os termos do
serviço e a legislação aplicável.
