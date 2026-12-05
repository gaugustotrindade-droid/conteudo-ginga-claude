# Ligar o GitHub — passo a passo (2026-12-04)

A criação direta pela Ginga falhou com erro 403: a integração do GitHub dela só acessa repositórios que o Gabriel escolher, não cria repositórios novos. Por isso este passo é manual e leva poucos minutos.

## 1. Criar o repositório

1. No GitHub, **New repository**
2. Nome: `conteudo-ginga-claude`
3. **Private**
4. Não marque nenhuma destas opções: *Add a README file*, *Add .gitignore*, *Choose a license* — a estrutura já existe e será enviada depois
5. **Create repository**

## 2. Liberar o acesso para a Ginga

No mesmo passo de seleção do app da Muse no GitHub, escolha a conta `gaugustotrindade-droid` e selecione o repositório `conteudo-ginga-claude` (ou todos, se preferir).

## 3. Avisar no chat

Diga "criei o repositório" aqui no chat. A Ginga verifica o acesso e envia para lá a pasta `conteúdo/` completa: `README.md`, `INSTRUCOES-PARA-O-CLAUDE-CODE.md`, `briefs/MODELO-BRIEF.md` e as pastas `briefs/`, `rascunhos/`, `aprovados/` e `publicados/`.

## 4. No PC Windows — clonar e abrir no Claude Code

```powershell
git clone https://github.com/gaugustotrindade-droid/conteudo-ginga-claude.git
cd conteudo-ginga-claude
```

Abra essa pasta no Claude Code e cole as instruções de `INSTRUCOES-PARA-O-CLAUDE-CODE.md` na primeira conversa com ele. A partir daí o fluxo é o do `README.md`: brief → rascunho → revisão da Ginga → aprovação do Gabriel → publicação.

## O que ainda falta saber

Conta pessoal ou de negócio no Instagram e no Facebook? Isso define se a publicação vai para um perfil pessoal ou uma Página — vale confirmar antes do primeiro post.
