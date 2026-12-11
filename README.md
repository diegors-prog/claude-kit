# claude-kit

Plugins para o [Claude Code](https://code.claude.com) em português, prontos para instalar.

| Plugin | Comandos | Para quê |
|---|---|---|
| [passagem](plugins/passagem) | `/passagem`, `/retomar` | Limpar o contexto sem perder o fio e sem o Claude repetir o que já deu errado |

## Instalação

Funciona em macOS, Windows e Linux. Precisa do Claude Code atualizado e do `git` instalado (no Windows, o [Git for Windows](https://git-scm.com/download/win)). O repositório é público: não precisa de login no GitHub.

Dentro do Claude Code, rode um comando de cada vez:

```
/plugin marketplace add diegors-prog/claude-kit
/plugin install passagem@claude-kit
```

Abra uma sessão nova para os comandos aparecerem. Para receber atualizações:

```
/plugin marketplace update claude-kit
```

O plugin fica instalado na máquina, não na conta: continua funcionando se você trocar de conta do Claude.

---

## passagem

Quanto mais longa a conversa, pior o Claude fica. O `/compact` resume a conversa, mas o resumo carrega junto as tentativas que já deram errado, e o Claude volta nelas. A saída é fazer uma **passagem de plantão**: antes de limpar, ele escreve um arquivo com o que importa, você confere, e a sessão nova começa daquele arquivo.

### Como usar

1. Quando a conversa ficar longa ou o mesmo erro voltar, rode `/passagem` (opcionalmente com um tema: `/passagem login-quebrado`).
2. Leia a seção 5 do arquivo gerado, **O que deu errado**. Toda tentativa que falhou precisa estar lá como `DESCARTADO`, com o motivo. Se faltar alguma, avise e ele corrige.
3. Rode `/clear` (ou abra uma sessão nova).
4. Rode `/retomar`. Ele lê a passagem, confere com o estado real do projeto, resume em 3 linhas e pergunta se pode seguir.

### O que o arquivo contém

| # | Seção | Conteúdo |
|---|---|---|
| 1 | Objetivo | O que se quer e o critério de pronto |
| 2 | Onde estamos | O que funciona, o que está pela metade, o que está bloqueado |
| 3 | Arquivos envolvidos | Caminho e papel de cada um |
| 4 | O que mudou | Arquivo por arquivo, commitado ou não |
| 5 | O que deu errado | `DESCARTADO: tentativa — por quê — prova` |
| 6 | Decisões e restrições | O que você decidiu e o que não pode ser feito |
| 7 | Estado do ambiente | Branch, o que está local ou publicado, como desfazer |
| 8 | Próximo passo | Uma ação concreta e como saber que deu certo |

Cada afirmação vem marcada como **[provado]** (com o comando ou teste que mostrou) ou **[não confirmado]**. Nada é dado como resolvido sem teste.

### Onde o arquivo fica

Em `.claude/passagens/AAAA-MM-DD-HHMM-tema.md`, dentro do projeto. Ele **nunca vai para o git**: a skill coloca a pasta no `.git/info/exclude`, que ignora só na sua máquina, sem mexer no `.gitignore` do projeto. Senhas, tokens e chaves nunca entram no arquivo.

### No chat do claude.ai

Sem o Claude Code, a passagem sai na própria conversa, num bloco para copiar e colar numa conversa nova. Para ter o comando no chat, compacte a pasta [`plugins/passagem/skills/passagem`](plugins/passagem/skills/passagem) em `.zip` e envie no claude.ai, na área de Skills das configurações.

---

## Créditos

A ideia da passagem de plantão vem do "arquivo de passagem" de [Felipe Tâmbara](https://central.felipetambara.com/arquivo-de-passagem). Este plugin é uma implementação própria, com seções extras (decisões, ambiente, marcação de prova) e o comando `/retomar`.

## Licença

[MIT](LICENSE)
