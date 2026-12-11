---
name: passagem
description: Gera um arquivo de passagem (handoff) antes de limpar o contexto — objetivo, estado atual, arquivos, mudanças, tentativas descartadas, decisões, ambiente e próximo passo — para uma sessão nova continuar do ponto certo sem repetir erros. Use quando o usuário chamar /passagem, pedir "arquivo de passagem" ou "handoff", ou quiser resetar a conversa e continuar depois.
argument-hint: "[tema curto]"
disable-model-invocation: true
---

# Passagem de plantão

Escreva um documento que permita a uma sessão nova, **sem acesso a esta conversa**, continuar o trabalho do ponto certo e sem repetir o que já foi descartado. Releia a conversa inteira, não só o final.

## 1. Levante os fatos antes de escrever

- Liste o que foi pedido, decidido, tentado, mudado e verificado.
- Confirme o estado real em vez de confiar na lembrança da conversa. Se o projeto usa git: branch atual, `git status`, `git diff --stat` e os commits recentes. Use só o que o projeto tem; não invente comandos.

## 2. Escolha onde salvar

**Com acesso a arquivos (Claude Code):**

- Pasta: `.claude/passagens/` na raiz do projeto (raiz do git, se houver; senão, o diretório de trabalho).
- Nome: `AAAA-MM-DD-HHMM-<tema>.md`. O `<tema>` é o argumento do usuário ou 2 a 4 palavras em minúsculas separadas por hífen.
- O arquivo **nunca** pode ir para o git. Se for um repositório git:
  1. Teste com `git check-ignore -q .claude/passagens/teste.md`.
  2. Se não estiver ignorado, descubra o arquivo de exclusão local com `git rev-parse --git-path info/exclude` e acrescente a linha `.claude/passagens/` nele.
  3. Isso ignora só nesta máquina. **Não** edite o `.gitignore` do projeto.

**Sem acesso a arquivos (chat):** escreva a passagem inteira na resposta, num único bloco de código markdown, para o usuário copiar.

## 3. Escreva exatamente estas seções, nesta ordem

```markdown
# Passagem — <tema>
_<data e hora> · projeto: <nome da pasta> · branch: <branch ou "sem git">_

## 1. Objetivo
O que se quer alcançar e por quê, em 1 a 3 frases. Critério de pronto, se houver.

## 2. Onde estamos
O que já funciona, o que está pela metade e o que está bloqueado.

## 3. Arquivos envolvidos
- `caminho/relativo` — papel deste arquivo no trabalho

## 4. O que mudou
Arquivo por arquivo: o que foi alterado e se está commitado, só local ou aplicado em outro ambiente.

## 5. O que deu errado (não repetir)
- DESCARTADO: <tentativa ou hipótese> — por quê — prova: <comando, log, erro ou teste que mostrou>

## 6. Decisões e restrições
Escolhas do usuário e limites a respeitar (o que não fazer, o que precisa de autorização). A sessão nova não deve rediscutir isso.

## 7. Estado do ambiente
Branch e commits relevantes; o que está só local, enviado ou publicado/em produção; serviços ou processos alterados; como desfazer. Se nada saiu do repositório, diga isso.

## 8. Próximo passo
Uma ação concreta, não uma lista de desejos, e como saber que deu certo.
```

## 4. Regras

1. Escreva para quem não viu a conversa. Nada de "como falamos acima" nem de siglas sem explicação.
2. Não invente o que não aconteceu. Marque cada afirmação sobre o estado das coisas com **[provado: como]**, quando foi verificada por comando, teste ou log, ou com **[não confirmado]**, quando não foi.
3. Nada é "resolvido" ou "funciona" sem um teste que mostre isso. Corrigido e não testado se escreve "aplicado, não testado".
4. A seção 5 é a mais importante. Toda tentativa que falhou e toda hipótese derrubada entram como DESCARTADO, com o motivo. Na dúvida, liste e marque [não confirmado].
5. Nunca inclua senhas, tokens, chaves de API, cookies ou o conteúdo de arquivos `.env`; cite só o nome da variável ou do arquivo. Dados pessoais de terceiros (telefone, e-mail, documento) só no mínimo necessário e mascarados.
6. Seja curto: até umas 120 linhas. Detalhe longo vira referência a um arquivo ou comando, não cópia.
7. Escreva no idioma da conversa.

## 5. Ao terminar

1. Mostre a passagem inteira e diga o caminho do arquivo.
2. Peça a revisão da seção 5: liste cada DESCARTADO em uma linha e pergunte se falta alguma tentativa que falhou e se algo está dado como resolvido sem ter sido testado. Corrija o arquivo com as respostas.
3. Se apareceu um fato que vale além desta tarefa, sugira guardá-lo onde o usuário mantém as regras ou a memória do projeto. Não salve sozinho.
4. Diga como continuar:
   - **Claude Code:** "Quando estiver ok, rode `/clear` (ou abra uma sessão nova) e chame `/retomar`."
   - **Chat:** "Abra uma conversa nova, cole o bloco e escreva: leia esta passagem, me diga em 3 linhas onde estamos e siga do próximo passo sem repetir nada marcado como DESCARTADO."
