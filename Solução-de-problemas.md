# Solução de problemas

Qualquer dúvida de ambiente: `tidal-dl doctor`.

| Sintoma | Causa e solução |
|---|---|
| "Você não está logado" | rode `tidal-dl login` |
| Só baixa AAC | você entrou com `--device`. Refaça o login PKCE e confira `tidal-dl user` (plano e qualidade máxima) |
| "Apenas prévia (PREVIEW)" | assinatura inativa ou sem direito ao conteúdo |
| Álbum ficou `[INCOMPLETE]` | rode o mesmo comando de novo; só o que falhou é baixado. Ou use `tidal-dl retry` |
| Erro de remux | `--remux ffmpeg` (se houver ffmpeg) ou `--remux none` para guardar o `.mp4` bruto |
| Faixas sem tags | falta o `mutagen` (`pip install mutagen`) |
| `login: command not found` no a-Shell | use `python3 -m tidal_dl login` ou crie o alias |
| `[Errno 1] Operation not permitted` no a-Shell | a pasta de downloads está na raiz do container. Use `~/...` (vira `~/Documents`) |
| Erro de `dlopen` em extensão compilada (a-Shell) | `cryptography`, `numpy` e afins são opcionais. Não são necessários para áudio |
| `logout` avisa que o login pode continuar ativo | não conseguiu apagar o token do keyring. Apague-o pelo chaveiro do sistema |

## Login que não conclui

Se o app do Tidal abrir sozinho no fim do login e "engolir" o redirecionamento, abra o link de novo em outro navegador ou em aba anônima. Se o callback local não funcionar no a-Shell, o fluxo ainda oferece a colagem manual da URL.

## Reportar um problema

Abra uma [issue](https://github.com/kaduvercosa/tidal-dl-ultra/issues) com a versão (`pip show tidal-dl-ultra`), o sistema e a saída de `tidal-dl doctor --json`. **Nunca** cole o `credentials.json` nem tokens.
