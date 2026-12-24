# Solução de problemas

Diagnóstico geral primeiro: `tidal-dl doctor` (somente leitura, sem
segredos; `--json` para scripts).

- **Parece travado / demorando sem dizer nada** → na `master` (ainda
  não lançado; PyPI segue 0.5.11) nenhuma espera possível fica muda:
  linha viva aos 5 s com operação, serviço/item, tempo decorrido,
  tentativa e motivo; espera conhecida de 4 s ou mais (Retry-After/429,
  cooldown, pausa) avisa de imediato com contagem regressiva; linha
  permanente `[!]` aos 30 s e depois no máximo uma por minuto, com
  resumo das esperas longas no fim. Se nada aparece, confira
  `TIDAL_DL_DEMORA` (`off` desliga; `quiet` cala até 60 s) e `--quiet`.
  Nunca aparece token nem URL com query na linha. Ver [[Home]] e
  [[Configuração]].

- **"Você não está logado"** → `tidal-dl login` (PKCE). Ver [[Login]].
- **Só baixa AAC** → você entrou com `--device` (só AAC 320); refaça o
  login PKCE e confira `tidal-dl user` (plano e qualidade máxima).
- **"Apenas prévia (PREVIEW)"** → assinatura inativa ou sem direito ao
  conteúdo.
- **App do Tidal "engoliu" o retorno do login** → abra o link de novo em
  outro navegador ou aba anônima. Colar a URL de login de volta gera
  aviso e nova pergunta, sem recomeçar.
- **`login: command not found` no a-Shell** → o comando não está no PATH;
  use `python3 -m tidal_dl login` ou o alias de [[Instalação]].
- **Baixou "na pasta errada"** → confira `directory`/`video_directory`
  com `tidal-dl config` (não confie só no rótulo DESTINO do cabeçalho) e
  o caminho efetivo avisado na operação. Caminho de container antigo do
  a-Shell é remapeado para `~/Documents/...` mantendo a pasta; destino
  externo realmente indisponível (iCloud não montado) é preservado no
  config e o download usa o padrão do dispositivo só naquela operação,
  com aviso. Consultas e `--dry-run` não gravam config.
- **`Operation not permitted` no iPhone** → pasta fora do `Documents` do
  a-Shell. Ajuste `directory`/`video_directory` para dentro de
  `Documents` (`~/TidalDownloads` já é entendido assim).
- **Álbum ficou `[INCOMPLETE]`** → rode o mesmo comando de novo ou
  `tidal-dl retry`; só o que falhou é baixado. Álbum baixado com
  `--no-sentinel` (ou por versão antiga) não tem pendência registrada.
- **Instalação quebrada misturando versões** → publicado antigo
  (ultra-core `<0.9`) × núcleo 0.9.1 de outro programa editável. Instale
  os dois editáveis ou aguarde a publicação (ver [[Instalação]]).
- **Vídeo criptografado sem baixar / ficou `.ts`** → falta o extra
  `video` (cryptography) para a AES-128, ou falta ffmpeg para o remux
  `.mp4` (`--remux ffmpeg` se houver; `--remux none` guarda o bruto). O
  álbum não cai por causa do vídeo. Vídeo nunca foi testado contra o CDN
  real — ver [[Qualidade-e-vídeo]].
- **Erro de remux de áudio** → `--remux ffmpeg` (se houver ffmpeg) ou
  `--remux none` para guardar o `.mp4` bruto.
- **Faixas sem tags** → falta `mutagen` (`pip install mutagen`).
- **429 / lentidão** → reduza `--max-workers` ou ligue
  `--adaptive-workers`; o retry já respeita `Retry-After`. Em rede móvel
  ruim, `--concurrency 1`. Ver [[Desempenho-e-paralelismo]].
- **Qualidade menor que a pedida** → a exibida é a real entregue pela
  conta/região/faixa; fallback só desce quando a API confirma
  indisponibilidade e é avisado, nunca disfarçado (`--no-fallback`
  desliga). Confira plano/login em `tidal-dl user`.
- **Cor estranha/sem cor** → `accent_color` inválido cai na cor padrão
  com aviso e `WARN` no `doctor`, sem bloquear; nome válido (`red`,
  `vermelho`) e `R;G;B` são aceitos. `--no-color`/`NO_COLOR` desligam —
  e os links do `inspect` saem inteiros, copiáveis ([[Inspect]]).
- **Resetar** → `tidal-dl -r` (assistente de novo), `tidal-dl -p` (apaga
  só o banco de downloads já feitos), `tidal-dl -sc` (mostra a config).

## Mais sintomas

- **Destino/fallback avisado antes do download** → o caminho escolhido
  não pôde ser criado ou gravado no teste inicial; leia no aviso o motivo
  e o caminho efetivo. O default depende do runtime e do tipo de mídia —
  [[Armazenamento-e-falhas-de-escrita]].
- **`ENOSPC`, `EACCES` ou outro erro de escrita durante o download** → a
  transferência local falhou depois de começar: o item é interrompido,
  não muda de destino, não rebaixa a qualidade nem repete como falha de
  rede, e não deve constar como concluído. Libere espaço ou corrija as
  permissões antes de tentar novamente.
- **Token continua válido após `logout`** → pode ter falhado a remoção no
  keyring; remova no chaveiro do sistema. No a-Shell, confira o arquivo
  privado do perfil ([[Login]]).
- **Erro de conversão/remux de áudio** → `--remux auto` usa Python e
  FFmpeg como plano B; teste `--remux python` ou, com FFmpeg instalado,
  `--remux ffmpeg`. `none` deixa o transporte sem remux; não é conversão.
- **Vídeo termina em `.ts`** → normal sem FFmpeg; para MP4, instale o
  FFmpeg. HLS AES-128 também requer o extra `video`; a compatibilidade
  com o CDN real não está validada ([[Qualidade-e-vídeo]]).
- **`dlopen` / import nativo falha no iOS** → extras opcionais (`numpy`,
  `rapidfuzz`, `cryptography`) podem exigir wheels nativas; não são
  necessários para o download de áudio. Desinstale/evite o extra
  incompatível ([[Instalação]]).
- **`inspect --completo` sem análise espectral** → instale o extra
  `analyze` (`numpy`). `--verify-download` e o ReplayGain local precisam
  de FFmpeg ([[Inspect]], [[Tags-e-capas]]).
- **Duplicatas por fingerprint não funcionam** → `--find-duplicates`
  requer o extra `duplicates` e o executável externo `fpcalc`; sem ambos,
  use o comando `duplicates` sem fingerprint ([[Biblioteca]]).
- **Hook `--on-*` ignorado no a-Shell** → o a-Shell não executa
  subprocessos; use webhook ou ntfy, habilitando rede e credenciais
  ([[Hooks-e-eventos]]).
- **Fila informa ocupada** → só um processo consome a fila por vez;
  aguarde o consumidor terminar. Se ele foi encerrado à força, a marca
  expira após cerca de 30 s ([[Atalho-iOS-e-perfis]]).

## Cuidado com modificações e reportar

`tags`, `lyrics` e `organize` podem gravar ou mover arquivos existentes:
use `--dry-run` antes e mantenha backup independente.
`duplicates --mover` move para `_duplicatas`; `cleanup --apagar` pode
excluir temporários/pastas vazias — revise a prévia antes de apagar.
Journals `--undo` não substituem backup da mídia ([[Biblioteca]],
[[Sincronização-e-backups]]).

Para reportar, abra uma
[issue no GitHub](https://github.com/kaduvercosa/tidal-dl-ultra/issues)
com versão (`pip show tidal-dl-ultra`), sistema, comando reproduzível e a
saída de `tidal-dl doctor --json`, removendo dados privados. **Nunca**
anexe `credentials.json`, tokens, client secret, URLs privadas de webhook
nem dump integral do config. Limites conhecidos: [[Limitações-e-suporte]].
