# Orquestrador `udl` / `ultra-dl`

Comando único dos programas ultra, mora no **ultra-core**: reconhece o
programa pela URL (Qobuz/Tidal, hosts/subdomínios e prefixos) e repassa
comandos e flags ao programa certo.

- Lote misto (URLs de serviços diferentes no mesmo comando), `@lista.txt`,
  `--simular`.
- Busca perguntando a plataforma: `udl search <termo>` (alias `buscar`) abre o painel **Buscar onde?** (1 Qobuz, 2 Tidal, 3 Ambos); `--em` vai direto e `comparar` busca nos dois. A busca escolhida roda a
  busca de cada programa, um depois do outro; `udl comparar <termo>`
  (alias `compare`) mostra a mesma busca nos dois para comparar lado a
  lado; `--em qobuz|tidal|ambos` escolhe o programa. É a busca `search`
  de cada programa por baixo (no tidal, ver [[Comandos]]).
- Fila, `doctor` e config própria em `Documents/.ultra-dl`.
- Programa da URL não instalado: avisa com a instrução de instalação
  **por dispositivo** (iOS/a-Shell, Termux, Windows, macOS, Linux), sem um
  ausente bloquear o outro. Programa instalado mas quebrado vira aviso
  claro, sem traceback.
- `python3 -m ultra_core` abre a mesma CLI. Sem argumentos ou `--help`:
  home com logo `ULTRA`/`CORE` em `accent_color` e a versão do ultra-core
  em cinza logo abaixo, no desenho dos programas (mergeado na master do
  ultra-core, PR #31).
- **Estado honesto:** o `udl` está mergeado na master do ultra-core, que ainda
  está na versão **0.9.1** — ou seja, o `udl` **não foi publicado** e só
  aparece com ultra-core editável (ou em publicação futura). Não prometa `udl` a quem instalou só
  o PyPI; e o tidal do PyPI (0.5.8.5) nem aceita o ultra-core 0.9.1
  (pede `<0.9`) — para usar os dois da master, instale os dois editáveis
  (ver [[Instalação]]).
