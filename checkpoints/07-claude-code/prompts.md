# Prompts do Checkpoint 07 — Claude Code

Branch: `HA-19-prompts`

## Prompt 1

Prompt enviado: `Get /sobre`

- **Contexto:** nenhum. O prompt não informou o arquivo, o formato de resposta nem o autor. O agente precisou descobrir a rota-stub em `projeto/src/server.js` sozinho.
- **Tarefa:** implementar `GET /sobre`. O prompt não especificou os campos, então o agente assumiu `autor`, `modulos` e `versao`.
- **Critério de aceite:** nenhum definido no prompt. Os testes não foram executados por bloqueio do auto mode.

## Prompt 2

Prompt enviado:

```text
Contexto: estamos finalizando o Checkpoint 07 na branch HA-19-prompts. A rota GET /sobre
já foi criada em projeto/src/server.js, e precisamos validar o servidor e criar
checkpoints/07-claude-code/prompts.md conforme o modelo do curso.

Tarefa:
1. Rode ./trilha check 07 para validar a rota GET /sobre, o .mcp.json e a skill validar-checkpoint.
2. Crie checkpoints/07-claude-code/prompts.md com os 3 prompts desta entrega (## Prompt 1,
   ## Prompt 2 e ## Prompt 3), cada um com Contexto, Tarefa e Critério de aceite, e a seção
   "## O que precisei corrigir".
3. Rode ./trilha check 07 novamente para confirmar que tudo passou.

Critério de aceite: todos os checks de ./trilha check 07 devem passar (0 falhas).
```

- **Contexto:** a rota `GET /sobre` já existia no servidor. Faltavam o `prompts.md` e a validação final do checkpoint. O `.mcp.json` e a skill já estavam no repositório.
- **Tarefa:** rodar o check, criar o `prompts.md` no modelo do curso e rodar o check de novo.
- **Critério de aceite:** `./trilha check 07` sem nenhuma falha.

## Prompt 3

Prompt enviado:

```text
Contexto: a rota GET /sobre está em projeto/src/server.js, no objeto routes, com a chave
"GET /sobre". A app lê APP_VERSION para a versão, como o /health já faz.

Tarefa: suba a app na porta 3000 com node src/server.js (dentro de projeto/) e confira
com curl localhost:3000/sobre que a resposta é 200 com os campos autor, modulos e versao.

Critério de aceite:
- curl localhost:3000/sobre responde 200 com JSON contendo autor, modulos (9) e versao
- ./trilha check 07 passa na seção "Feature: GET /sobre"
- nenhuma outra rota muda de comportamento
```

- **Contexto:** a rota está no objeto `routes` de `projeto/src/server.js`. A versão vem de `APP_VERSION`, como em `/health`.
- **Tarefa:** subir a app e validar a resposta de `/sobre` com `curl`.
- **Critério de aceite:** `curl` responde 200 com `autor`, `modulos` (9) e `versao`, o check da seção `/sobre` passa e as demais rotas não mudam.

## O que precisei corrigir

- **Prompt 1 (`Get /sobre`) era curto demais.** O agente assumiu o nome do autor (`sheliaGuy`, que é o handle do git e não necessariamente o nome da pessoa) e não tinha como saber qual era o nome real. Deveria ter perguntado ou marcado como placeholder.
- **Os testes não foram executados na primeira tentativa.** O auto mode ficou indisponível e bloqueou o `Bash`, então a rota não foi testada com `curl` nem com `./trilha check`. Só depois a validação explícita foi pedida e feita.
- **Lição:** um prompt com contexto, tarefa e critério de aceite explícitos (como o Prompt 2) evitou essas suposições. Quando o agente não consegue rodar a validação, ele deve dizer isso e não declarar a tarefa concluída.
