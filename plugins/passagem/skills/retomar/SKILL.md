---
name: retomar
description: Retoma o trabalho a partir da passagem mais recente gerada por /passagem — lê o arquivo, confere com o estado real do projeto e resume em 3 linhas antes de continuar do próximo passo, sem repetir o que foi descartado. Use quando o usuário chamar /retomar ou pedir para continuar de uma passagem/handoff.
argument-hint: "[caminho da passagem]"
disable-model-invocation: true
---

# Retomar de uma passagem

## 1. Encontre a passagem

- Se o usuário passou um caminho, use esse arquivo. Se colou o texto, use o texto.
- Senão, procure em `.claude/passagens/` na raiz do projeto e pegue a mais recente pelo nome (`AAAA-MM-DD-HHMM-...`).
- Se houver mais de uma do mesmo dia com temas diferentes, pergunte qual.
- Se não houver nenhuma, diga isso e pare.

## 2. Leia a passagem inteira

## 3. Confira com o estado real, sem alterar nada

- Os arquivos da seção 3 existem?
- As mudanças da seção 4 estão lá? Use `git status`, `git diff` e `git log`, ou leia os arquivos.
- A branch e os commits da seção 7 batem?

Nesta etapa só leia. Não rode testes demorados, não instale nada e não mexa em nada fora do projeto.

## 4. Responda neste formato

- **Objetivo:** …
- **Onde estamos:** …
- **Próximo passo:** … e como saber que deu certo
- **Divergências:** o que não bate com a passagem, ou "nenhuma"

Depois pergunte "Sigo com o próximo passo?" e espere. Se o usuário já pediu para seguir direto ao chamar (por exemplo, "/retomar e segue"), siga sem perguntar.

## 5. Durante o trabalho

- O que está como DESCARTADO na seção 5 não pode ser repetido, a menos que o usuário peça ou apareça uma prova nova. Nesse caso, diga qual é a prova antes.
- As decisões e restrições da seção 6 valem como regra.
- O que está marcado [não confirmado] precisa ser verificado antes de servir de base para outra coisa.
- Se uma divergência mudar o plano, avise antes de seguir.
