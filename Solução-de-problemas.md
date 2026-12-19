# Solução de problemas

Comece por `tidal-dl doctor` (ou `tidal-dl doctor --json`). Por padrão, o diagnóstico só lê estado; use `doctor --fix` apenas se autorizar ajustes de permissão e criação de pasta ausente.

| Sintoma | Causa provável e ação |
|---|---|
| `Você não está logado` / 401 | Rode `tidal-dl login`; confira `tidal-dl user`. Se o perfil for diferente, use `--perfil NOME` também no login. |
| Só baixa AAC | Login `--device` é AAC. Refaça com PKCE; verifique plano, região e qualidade máxima de `tidal-dl user`. |
| `PREVIEW` ou prévia curta | A conta/assinatura pode não ter direito ao stream completo. Verifique assinatura e disponibilidade da faixa. |
| Qualidade inferior à solicitada | Serviço pode não oferecer tier maior, ou conta/região restringe. Veja motivo no resumo e use `--no-fallback` se preferir falhar em vez de descer. |
| Álbum `[INCOMPLETE]` | Repita o mesmo link ou use `tidal-dl retry [PASTA]`. Pendência precisa de sentinela; `--no-sentinel` impede retomada. |
| `Permission denied` / `[Errno 1]` no a-Shell | Use destino dentro de `~/Documents` (`~/TidalDownloads` é mapeado para lá) ou selecione destino externo via Arquivos. Não grave na raiz do container. |
| Aviso de destino/fallback antes do download | O caminho escolhido não pôde ser criado ou gravado no teste inicial. Leia no aviso o motivo e o caminho efetivo; o default usado depende do runtime e do tipo de mídia. Veja [[Armazenamento e falhas de escrita]]. |
| `ENOSPC`, `EACCES` ou outro erro de escrita durante o download | A transferência local falhou depois de começar. O item é interrompido e não muda de destino, não rebaixa qualidade nem repete como falha de rede; libere espaço ou corrija permissões antes de tentar novamente. O item não deve constar como concluído. |
| `tidal-dl: command not found` no a-Shell | Use `python3 -m tidal_dl ...` ou configure alias após instalar no a-Shell. |
| Token continua válido após `logout` | Pode ter falhado remoção no keyring. Remova no chaveiro do sistema; no a-Shell, confira arquivo privado do perfil. |
| Erro de conversão/remux de áudio | `--remux auto` usa Python e FFmpeg como plano B. Teste `--remux python` ou, com FFmpeg instalado, `--remux ffmpeg`. `none` deixa o transporte sem remux; não é conversão. |
| Vídeo termina em `.ts` | Normal sem FFmpeg. Para MP4, instale FFmpeg. HLS AES-128 também requer extra `video`; compatibilidade com CDN real não está validada. |
| Arquivo sem tags após baixa | Verifique dependências da instalação e integridade/permissões do arquivo. `mutagen` é dependência normal; dados ausentes no serviço não são inventados. |
| `dlopen` / import nativo falha no iOS | Extras opcionais (`numpy`, `rapidfuzz`, `cryptography`) podem exigir wheels nativas; não são necessários para download de áudio. Desinstale/evite o extra incompatível. |
| `inspect --completo` sem análise espectral | Instale extra `analyze` (`numpy`). `--verify-download` e ReplayGain local precisam de FFmpeg. |
| Duplicatas por fingerprint não funcionam | `--find-duplicates` requer extra `duplicates` e executável externo `fpcalc`; sem ambos, use o comando `duplicates` sem fingerprint. |
| Hook `--on-*` ignorado no a-Shell | a-Shell não executa subprocessos. Use webhook ou ntfy, habilitando rede e credenciais. |
| Download fila informa ocupada | Só um processo consome a fila por vez. Aguarde o consumidor terminar; se encerrado à força, a marca expira após cerca de 30 s. |

## Login que não conclui

Se o app Tidal interceptar o redirecionamento, abra o link em outro navegador ou aba privada. O fluxo PKCE aceita colar a URL final. No a-Shell, se callback loopback não funcionar, cole a URL solicitada no terminal.

## Cuidado com modificações

`tags`, `lyrics` e `organize` podem gravar ou mover arquivos existentes. Use `--dry-run` antes e mantenha backup independente. `duplicates --mover` move para `_duplicatas`; `cleanup --apagar` pode excluir temporários/pastas vazias; revise a prévia antes de apagar. Journals `--undo` não substituem backup da mídia. Veja [[Biblioteca]] e [[Sincronização e backups]].

## Reportar um problema

Abra [issue no GitHub](https://github.com/kaduvercosa/tidal-dl-ultra/issues) com versão (`pip show tidal-dl-ultra`), sistema, comando reproduzível e saída de `tidal-dl doctor --json`, removendo dados privados. **Nunca** anexe `credentials.json`, tokens, client secret, URLs privadas de webhook nem dump integral do config.
