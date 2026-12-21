# Armazenamento e falhas de escrita

## Escolha e teste do destino

O download tenta primeiro o destino escolhido por configuração ou pela
linha de comando (`directory` para áudio; `video_directory`/
`--video-directory` para vídeo). Uma pasta ausente que possa ser criada é
criada. Antes de iniciar a transferência, o programa testa se consegue
gravar nesse local.

Se a criação ou o teste de escrita falhar, o programa usa o default do
projeto para aquele tipo de mídia e aquela operação. O aviso informa o
caminho indisponível, o motivo e o caminho efetivo. Essa troca não altera
o `config.ini`. Os arquivos auxiliares do download acompanham a mídia;
configuração, credenciais e bancos de perfil não mudam de lugar. Se
também não for possível gravar no default, o item falha com erro
explícito.

| Runtime | Áudio | Vídeo |
|---|---|---|
| a-Shell/iOS com `TIDAL_DL_IOS_HOME` | `$TIDAL_DL_IOS_HOME/TidalDownloads` | `$TIDAL_DL_IOS_HOME/TIDAL Vídeos` |
| a-Shell/iOS sem a variável | `~/Documents/TidalDownloads` | `~/Documents/TIDAL Vídeos` |
| Outros runtimes | `TidalDownloads`, relativo ao diretório de trabalho atual | `TIDAL Vídeos`, relativo ao diretório de trabalho atual |

No a-Shell, `~/...` designa a área `~/Documents` visível em Arquivos, e
caminho gravado de container antigo (UUID trocado na reinstalação, mesmo
sufixo `Documents/...`) é autocorrigido uma vez para `~/Documents/...`
(ver [[Instalação]]). Caminhos externos selecionados pelo app, como
iCloud Drive, são tentados primeiro; o iCloud não recebe tratamento
especial nem sincronização própria do programa
([[Sincronização-e-backups]]).

## Falha local depois que a transferência começa

O fallback de destino vale para a seleção e o teste antes do início. Se a
escrita local falhar durante o item — por exemplo, por falta de espaço
(`ENOSPC`) ou permissão negada (`EACCES`) — o programa interrompe aquele
item e informa a falha. Não troca de destino no meio do item, não rebaixa
a qualidade e não trata esse erro como falha de rede para repetir a
transferência. Em lotes, a falha é registrada para o item e os demais
seguem conforme o comando.

O item com falha não é declarado concluído. Verifique espaço livre e
permissões e escolha ou configure um destino gravável antes de tentar
novamente. `--check-storage` estima e verifica o espaço antes do álbum,
mas não impede uma falha de escrita que ocorra depois que a transferência
começou.

## Áudio em staging e publicação

O áudio é escrito primeiro em um arquivo temporário de staging, com
prefixo `~tmp_`. O arquivo final só é publicado depois que o download
passa pela verificação. Assim, um arquivo final existente é preservado:
uma tentativa nova não o sobrescreve, e uma falha de gravação ou
verificação não deve registrar o item como baixado/concluído. Falha ao
gravar tags ou `.lrc` também conta como falha do item; não deve disparar
um estado de sucesso.

O estado de retomada de álbum usa sentinelas quando habilitadas: uma
falha pode deixar o álbum incompleto para nova tentativa.
`--no-sentinel` desativa esse registro. A publicação do áudio após a
verificação é distinta da opção `--verify-download`, que solicita
decodificação adicional com FFmpeg. Consulte [[Qualidade-e-vídeo]] e
[[Biblioteca]].

## Vídeos

Vídeos usam destino e fallback próprios, separados dos de áudio. Se
ocorrer erro local de escrita após o início, o item de vídeo também falha
sem trocar de destino. O comportamento de contêiner (`.mp4` ou `.ts`) e
seus metadados estão em [[Qualidade-e-vídeo]].

## Diagnóstico

Se o caminho escolhido não passar no teste inicial, confira o aviso para
distinguir o caminho solicitado do fallback usado. Se a falha ocorrer
após o início, confira espaço, permissões e montagem do volume; não
conclua que houve fallback só porque o destino era inacessível antes.
Veja [[Solução-de-problemas]] para ações por erro.
