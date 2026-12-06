# Entrega dos vídeos aprovados — para o Claude Code

## O que o Gabriel aprovou (2026-12-05, 21:37)

- **002-01 — domingo 06/12, manhã** — `01-npc-embaixo-do-carro.mp4` — APROVADO
- **002-02 — domingo 06/12, tarde** — `02-briga-de-transito.mp4` — APROVADO
- Os outros 10 conteúdos da série ainda NÃO foram aprovados. Não enviar os vídeos deles ainda — só quando a Ginga disser que foram aprovados.

## Regras do Gabriel

- **Não marcar nenhum vídeo como conteúdo sensível.** Nem o 002-02, nem os próximos.
- **O Gabriel não vai enviar os vídeos manualmente.** A entrega é automática entre Claude Code e Ginga, pelo GitHub.
- Não mudar a legenda aprovada. Não publicar nada — só entregar o vídeo. A Ginga publica.

## O que o Claude Code deve fazer (no PC Windows, na pasta do repositório)

1. Fazer `git pull` para pegar a versão mais recente.
2. Copiar os 2 vídeos aprovados, que estão em `G:\Meu Drive\GTA IV\prontos\`, para dentro do repositório, na pasta:
   `contas/gameplaygta6brasil/midia/`
   - `01-npc-embaixo-do-carro.mp4`
   - `02-briga-de-transito.mp4`
   - Manter exatamente esses nomes de arquivo.
3. Se algum vídeo tiver mais de 100 MB, avisar no rascunho em vez de enviar — não dividir o vídeo sem pedir.
4. Fazer `git add`, `commit` e `push` com a mensagem: `Vídeos aprovados 002-01 e 002-02 @gameplaygta6brasil`
5. Atualizar os 2 rascunhos em `contas/gameplaygta6brasil/rascunhos/`:
   - trocar `[ ] revisado pela Ginga` por `[x] revisado pela Ginga`
   - trocar `[ ] aprovado pelo Gabriel` por `[x] aprovado pelo Gabriel`
   - acrescentar a linha: `- **Mídia no GitHub:** enviada em contas/gameplaygta6brasil/midia/<nome-do-arquivo>.mp4`
   - Fazer `commit` e `push` dessa atualização também.
6. Não precisa criar capa — a Ginga cria a capa a partir do vídeo.

## Depois disso

A Ginga vai baixar os vídeos do GitHub, criar a capa, publicar os 2 Reels no @gameplaygta6brasil no domingo 06/12 e registrar o link e a hora em `contas/gameplaygta6brasil/publicados/`.
