# Rotina semanal — @gameplaygta6brasil (Claude Code + Ginga)

> **PAUSADA desde 10/12/2026, por decisão do Gabriel: a ideia foi engavetada por enquanto.** O Claude Code não cria mais levas (nenhuma leva na sexta 11/12) nem faz a análise de segunda. Volta só quando o Gabriel pedir.

Combinado pelo Gabriel em 06/12/2026. Vale até ele mudar.

## Objetivo

Fazer o @gameplaygta6brasil crescer, sempre com conteúdo de GTA 6, para o **público brasileiro**. Pode estudar perfis gringos como referência, mas o conteúdo é para o Brasil.

**2 Reels por dia, todos os dias (segunda a domingo) = 14 por semana**, um de manhã e um à tarde.

## Calendário

| Quando | Quem | O quê |
|---|---|---|
| **Sexta, 07h** | Claude Code | Cria a leva da semana seguinte (segunda a domingo): brief `contas/gameplaygta6brasil/briefs/NNN-semana-AAAA-MM-DD.md`, 14 vídeos prontos em `G:\Meu Drive\GTA IV\prontos\` e 14 rascunhos em `rascunhos/` com a legenda pronta. Commit + push. |
| Sexta → domingo | Ginga + Gabriel | A Ginga revisa os rascunhos e mostra ao Gabriel. O que o Gabriel aprovar, a Ginga marca no rascunho: `[x] revisado pela Ginga` e `[x] aprovado pelo Gabriel`, e dá push. |
| Depois da aprovação | Gabriel + Claude Code | Não há envio automático dos vídeos aprovados. Quando o Gabriel aprovar, a Ginga deixa um `ENTREGA-*.md` dizendo quais foram aprovados (como o `ENTREGA-VIDEOS-APROVADOS.md`) e o Gabriel pede ao Claude Code para enviar. O Claude Code copia o vídeo para `contas/gameplaygta6brasil/midia/`, acrescenta no rascunho a linha `- **Mídia no GitHub:** enviada em contas/gameplaygta6brasil/midia/<arquivo>.mp4` e dá push. |
| Cada dia | Ginga | Baixa o vídeo do GitHub, cria a capa, publica e registra link e hora em `publicados/`. |
| **Segunda, até 14h** | Ginga | Grava os números da semana em `contas/gameplaygta6brasil/desempenho/AAAA-MM-DD-numeros.md` (modelo abaixo). |
| **Segunda, 15h** | Claude Code | Analisa se o perfil está crescendo e grava `desempenho/AAAA-MM-DD-analise.md` com a decisão para a próxima leva. Push. |

**Primeira leva (sexta 11/12):** a série 002 termina na sexta 11/12, então a primeira leva cobre de **sábado 12/12 a domingo 20/12 = 18 conteúdos** (brief 003, rascunhos 003-01 a 003-18). Sábado 12/12 de manhã fica apertado: depende de o Gabriel aprovar ainda na sexta. Da sexta 18/12 em diante, são 14 por semana, de segunda a domingo.

## Modelo dos números (Ginga, toda segunda)

```markdown
# Números — semana de DD/MM a DD/MM

- Seguidores hoje: N (semana passada: N)
- Alcance da conta na semana: N
- Visitas ao perfil na semana: N

| Rascunho | Publicado em | Visualizações | Curtidas | Comentários | Salvamentos | Compartilhamentos | Seguidores vindos do Reel |
|---|---|---|---|---|---|---|---|
| 003-01 | 14/12 09h | | | | | | |

Observações da Ginga: (o que viu de diferente, comentários do público, ideias)
```

## Como decidir se está crescendo

- **Está crescendo:** seguidores subiram em relação à semana anterior **e** a mediana de visualizações por Reel não caiu mais que 20%. → Mantém o formato; faz mais do tipo de cena que foi melhor.
- **Parado ou caindo** (seguidores iguais ou menos, ou mediana de visualizações caiu mais que 20%) por **2 semanas seguidas**: o Claude Code propõe outro tipo de conteúdo de GTA 6 na análise de segunda, com 2 a 3 opções e exemplos de perfis (brasileiros e gringos) que estão indo bem com elas. A Ginga responde no mesmo arquivo, na seção "Resposta da Ginga", até quinta. Na sexta, a leva nova testa a opção escolhida, misturada com o formato atual (ex.: 8 do atual + 6 do novo), para comparar.
- Qualquer formato novo passa pela aprovação do Gabriel como sempre, post a post.

## Regras que não mudam

- Não marcar nenhum vídeo como conteúdo sensível.
- Não mudar legenda aprovada. Mudança depois da aprovação precisa de nova aprovação.
- O Claude Code não publica nada; a Ginga publica.
- O vídeo só sobe para o GitHub depois de aprovado.
- Não inventar data de lançamento, preço ou novidade do GTA 6.
- Máximo de 5 hashtags por legenda. Crédito ao canal de origem no fim da legenda.
- Se precisar de algo do Gabriel, o Claude Code avisa no celular dele e anota em `contas/gameplaygta6brasil/PRECISA-DO-GABRIEL.md`.
