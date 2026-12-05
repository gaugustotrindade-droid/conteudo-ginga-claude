# Conteúdo — Claude Code + Ginga

Fluxo combinado para criação e postagem no Instagram e no Facebook.

## Quem faz o quê

- **Claude Code — criação:** escreve legendas, roteiros, ideias e calendários; organiza os arquivos aqui.
- **Ginga (Muse) — publicação e análise:** adapta o texto para cada rede, mostra a versão final para o Gabriel aprovar e só então publica/agenda. Depois devolve o desempenho para orientar a próxima leva.
- **Gabriel — aprovação:** nada é publicado sem ele ver e aprovar o texto e a mídia exatos, para cada rede.

Não há conexão direta entre Claude Code e Ginga — a pasta é a ponte entre os dois.

## Pastas

| Pasta | Para quê |
|---|---|
| `briefs/` | O pedido de cada conteúdo. Comece sempre por aqui. |
| `rascunhos/` | Textos e roteiros criados pelo Claude Code, ainda não aprovados. |
| `aprovados/` | Versão final revisada pela Ginga, pronta para publicar — só entra aqui depois da aprovação do Gabriel. |
| `publicados/` | Registro do que foi ao ar: link, data/hora e rede. |

## Fluxo, passo a passo

1. Gabriel (ou o Claude Code) cria um brief em `briefs/` — use o modelo `briefs/MODELO-BRIEF.md`.
2. Claude Code cria o rascunho em `rascunhos/`, seguindo o brief.
3. Ginga revisa, adapta para Instagram e Facebook (formato, tamanho, hashtags) e mostra a versão final.
4. Gabriel aprova — ou pede ajuste.
5. Ginga publica/agenda e registra em `publicados/` com link e horário.
6. Ginga devolve o desempenho (visualizações, interações, seguidores) para o Claude Code criar a próxima leva com base nisso.

## Regras

- Nunca inventar fatos em nome do Gabriel: preço, data, promoção, evento ou disponibilidade só entram no texto se ele (ou a conta dele) confirmar.
- Aprovação vale só para o que foi visto: qualquer mudança de legenda, mídia, ordem, rede ou horário precisa de nova aprovação.
- Nunca colar login, senha ou chave de API aqui, no chat ou nos arquivos.
- Para publicar, a conta de Instagram/Facebook precisa estar conectada na Central de Contas da Meta — a Ginga ajuda com isso quando o Gabriel quiser.

## Várias contas (2026-12-05)

Gabriel tem várias contas. A lista oficial está em `CONTAS.md` — leia antes de criar ou publicar qualquer coisa.

- **Instagram, 4 contas ligadas:** @agentuai (pessoal), @gameplaygta6brasil (pessoal), @axadinhosasml (profissional), @gabrielaugusto (profissional).
- **Facebook:** perfil pessoal Gabriel Augusto ligado; Páginas ainda não verificadas (pediu consentimento profissional).
- **Regra:** um brief = uma conta. O conteúdo fica em `contas/<conta>/briefs/`, `rascunhos/`, `aprovados/` e `publicados/`. Nunca publique em outra conta sem aprovação explícita para ela.

As pastas `briefs/`, `rascunhos/`, `aprovados/` e `publicados/` na raiz ficam como área geral/compartilhada; o trabalho por conta vai em `contas/`.

## Decidido (2026-12-04)

- **Sincronização:** GitHub — repositório `conteudo-ginga-claude`, privado, conta `gaugustotrindade-droid`. Repositório ainda não criado em 2026-12-05 — precisa ser criado manualmente no GitHub, a integração não consegue criar.
- **Claude Code:** roda no PC Windows do Gabriel.

## Para ligar no PC Windows (depois de criar o repositório no GitHub)

```powershell
git clone https://github.com/gaugustotrindade-droid/conteudo-ginga-claude.git
cd conteudo-ginga-claude
```

Depois é só abrir essa pasta no Claude Code e trabalhar dentro dela. O que ele criar em `rascunhos/` a Ginga vê; o que a Ginga colocar em `aprovados/` e `publicados/` ele vê aí.

> Na criação do repositório no GitHub, não marque para criar README, .gitignore ou licença — a estrutura já existe aqui e será enviada pela Ginga assim que o repositório existir e o acesso estiver liberado para ela.
