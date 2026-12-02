---
description: Validar e corrigir entregas de um checkpoint da trilha-terminal antes do commit
---

Use esta skill sempre que o usuário pedir para validar, revisar ou finalizar um checkpoint da trilha.

1. Identifique o número do checkpoint atual pela branch do Git ou pelo pedido do usuário.
2. Leia o script correspondente em `checks/<NN>-*.sh` para conferir todos os requisitos exigidos.
3. Execute `./trilha check <NN>` na raiz do repositório e analise cada item que falhar.
4. Verifique se os arquivos modificados seguem as instruções descritas no `CLAUDE.md`.
5. Rode os testes da aplicação em `projeto/` para garantir que nenhuma rota existente quebrou.
6. Confira se o servidor sobe corretamente com `node src/server.js` e responde às rotas esperadas.
7. Revise o `git diff` e o `git status` para confirmar que não há segredos ou arquivos temporários.
8. Verifique se a documentação do checkpoint (`prompts.md` ou `LEIAME.md`) está completa e clara.
9. Sugira a mensagem de commit seguindo Conventional Commits com a chave da issue do Jira (ex: `feat(HA-19): ...`).
10. Confirme com o usuário antes de executar qualquer push ou alteração destrutiva no repositório.
