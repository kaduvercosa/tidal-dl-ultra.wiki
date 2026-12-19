# Limitações e suporte

Esta página separa recursos implementados de integrações, possibilidades e limites. A API do Tidal e a disponibilidade de conteúdo podem mudar; a versão instalada e `tidal-dl <comando> -h` determinam flags atuais.

## Dependências e plataforma

- Áudio normal e remux Hi-Res DASH para FLAC usam Python e não exigem FFmpeg. FFmpeg é opcional para remux de vídeo a MP4, decodificação `--verify-download`, `inspect --completo` e ReplayGain retroativo.
- Análise espectral de `inspect` requer `numpy`. Fingerprint precisa de extra `duplicates` **e** `fpcalc` instalado no sistema. Vídeo AES-128 requer extra `video`/`cryptography`.
- a-Shell suporta fluxo de áudio e Atalhos, mas não keyring e não cria subprocessos para hooks de comando. Os hooks HTTP podem ser usados com rede, conforme serviço. Limites/instabilidade do iOS são externos ao cliente.
- Download de vídeo é implementado com parser/fixtures sintéticos, mas não foi validado contra CDN real. A compatibilidade com futuros manifestos/criptação do serviço não é garantida.

## APIs, conta e conteúdo

- Assinatura, território, permissões do app e disponibilidade da faixa limitam a qualidade. Login por código de dispositivo é somente AAC; para lossless/Hi-Res use PKCE.
- Áudio DRM/criptografado não é descriptografado. Projeto não remove DRM.
- API v2 é experimental, opt-in e para download de faixa individual, com credencial autorizada `THIRD_PARTY`; API v1 continua sendo caminho normal.
- O cliente lê playlists/favoritos, mas não cria nem edita playlists na conta. `sync-playlist` espelha somente em pasta local.
- Importação de playlists de terceiros trabalha com formatos/fontes suportados, não autentica nos serviços proprietários de forma automática.

## Nuvem, backups e persistência

Não há sincronização automática do diretório de músicas ou dos bancos com iCloud/Drive, nem ferramenta de backup/restauração. Um diretório externo escolhido no Files, que pode ser iCloud Drive, é simplesmente usado como destino; o sistema Apple trata sua sincronização. Journals de `undo` não são backups de áudio. Veja [[Sincronização e backups]].

## Reportar problemas

Execute `tidal-dl doctor --json` e consulte [[Solução de problemas]]. Abra uma [issue no GitHub](https://github.com/kaduvercosa/tidal-dl-ultra/issues) com versão, sistema e diagnóstico não sensível. Nunca publique `credentials.json`, access/refresh token, client secret, URL privada de webhook ou dump de configuração com segredos. O software é independente e deve ser usado conforme termos do serviço e legislação aplicável.
