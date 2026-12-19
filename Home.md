# tidal-dl-ultra

`tidal-dl-ultra` é um cliente de terminal em Python para baixar áudio do Tidal nos tiers disponíveis à conta, organizar arquivos locais e manter um catálogo local. Também oferece downloads HLS de vídeos musicais, com as limitações de plataforma descritas em [[Vídeos]] e [[Limitações e suporte]]. É um projeto independente, sem afiliação ao Tidal.

## Comece

```bash
pip install tidal-dl-ultra
tidal-dl login
tidal-dl dl https://tidal.com/browse/album/123456
```

Para requisitos, extras e a-Shell, consulte [[Instalação]]. Para login e primeiros downloads, veja [[Login e primeiros passos]].

## Recursos

- Baixa álbuns, faixas, playlists e discografias de artistas. O áudio Hi-Res via DASH é remuxado para FLAC em Python, sem re-encode e sem FFmpeg obrigatório.
- Mede/apresenta a qualidade real entregue por faixa, controla fallback, rede, filtros e formatação. Consulte [[Download e qualidade]] e [[Configuração]].
- Retoma álbuns incompletos, deduplica pelo banco local e mantém fila de links para Atalhos do iOS.
- Mantém catálogo local, sincroniza favoritos para o catálogo, verifica pastas, revisa bibliotecas e sincroniza pastas locais com playlists do Tidal. Não cria playlists na conta.
- Grava tags, letras, capas e metadados; inclui comandos retroativos para letras e tags. Consulte [[Letras]] e [[Tags e capas]].
- Oferece hooks opcionais para eventos, webhooks, ntfy e reescaneamento de servidores de música. Consulte [[Hooks e eventos]].
- Funciona em iPhone/iPad com a-Shell, usando Documents ou uma pasta externa escolhida no app Arquivos. O projeto não sincroniza automaticamente com iCloud. Consulte [[iOS e a-Shell]] e [[Sincronização e backups]].
- Testa destinos de áudio/vídeo antes do download, usa fallback runtime com aviso quando necessário e registra falhas de escrita durante a transferência sem declarar sucesso. Consulte [[Armazenamento e falhas de escrita]].

## Navegação

| Página | Conteúdo |
|---|---|
| [[Instalação]] | PyPI, extras opcionais, Docker e atualização |
| [[Login e primeiros passos]] | OAuth, assistente inicial e primeiros comandos |
| [[Comandos]] | subcomandos, opções globais e códigos de saída |
| [[Download e qualidade]] | tiers, fallback, transporte, retomada e nomes |
| [[Armazenamento e falhas de escrita]] | destinos, defaults por runtime, staging de áudio e falhas locais |
| [[Configuração]] | `config.ini`, perfis, pastas e variáveis |
| [[Biblioteca]] | catálogo, scan, favoritos, duplicatas e revisão |
| [[Sincronização e backups]] | playlists, diretórios, iCloud e cópias manuais |
| [[Letras]] | fontes, sincronia, tradução e retroativo |
| [[Tags e capas]] | tags, ReplayGain, imagens e arquivos auxiliares |
| [[Vídeos]] | HLS, saída, dependências e limitações |
| [[iOS e a-Shell]] | instalação e Atalhos no iPhone/iPad |
| [[Hooks e eventos]] | notificações, integrações e segurança |
| [[Limitações e suporte]] | recursos ausentes e estado de validação |
| [[Solução de problemas]] | diagnóstico e falhas comuns |
| [[Desenvolvimento]] | arquitetura, testes e API v2 experimental |

## Projetos relacionados

- [qobuz-dl-ultra](https://github.com/kaduvercosa/qobuz-dl-ultra) compartilha formatos locais e o catálogo.
- [ultra-core](https://github.com/kaduvercosa/ultra-core) fornece partes comuns de tags, letras, nomes e interface.
- [README do repositório](https://github.com/kaduvercosa/tidal-dl-ultra#readme) descreve o conjunto de recursos.
