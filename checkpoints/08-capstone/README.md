# Capstone: notas da equipe

## Épico
Épico: HA-20 — API de notas (`POST /notas` e `GET /notas`), versão 1.0.0.

Issues:
- HA-20 — API `/notas` (branch `feat/HA-20-api-notas`)

Pendente de preencher no Jira: as demais issues do épico (Docker/compose, k3s e documentação), com seus links.

## O que foi entregue
A app ganhou um mural de notas, persistido no Postgres. A versão passou para **1.0.0** em `package.json`, `APP_VERSION` do compose, ConfigMap do k3s, tag da imagem `trilha-app:1.0.0` e tag do git `v1.0.0`.

**`POST /notas`** grava uma nota e responde 201. Sem `texto`, com texto vazio ou só com espaços, ou com JSON inválido, responde 400.

```bash
curl -i -X POST localhost:3000/notas \
  -H 'content-type: application/json' \
  -d '{"texto":"primeira nota"}'
# 201
# {"id":1,"texto":"primeira nota","criada_em":"2026-12-02T20:55:58.021Z"}

curl -i -X POST localhost:3000/notas \
  -H 'content-type: application/json' \
  -d '{}'
# 400
# {"erro":"campo 'texto' é obrigatório"}

curl -i -X POST localhost:3000/notas \
  -H 'content-type: application/json' \
  -d 'isso não é json'
# 400
# {"erro":"JSON inválido"}
```

**`GET /notas`** responde 200 com todas as notas, da mais nova para a mais antiga.

```bash
curl -s localhost:3000/notas
# [{"id":3,"texto":"segunda nota","criada_em":"2026-12-02T20:55:59.195Z"},
#  {"id":1,"texto":"primeira nota","criada_em":"2026-12-02T20:55:58.021Z"}]
```

A tabela `notas` é criada no `ensureSchema()`, ao lado da `visitas`:

```sql
CREATE TABLE IF NOT EXISTS notas (
  id SERIAL PRIMARY KEY,
  texto TEXT NOT NULL,
  criada_em TIMESTAMPTZ DEFAULT now()
);
```

Nenhuma dependência nova foi adicionada: o corpo da requisição é lido com Node puro, e a única dependência continua sendo o `pg`.

## Como rodar
Os comandos abaixo partem da raiz do repositório.

### Local, com Docker Compose
```bash
cd projeto
docker compose up --build
```

Com a app no ar em `localhost:3000`, use os exemplos de `curl` da seção anterior. Para derrubar e apagar o volume do banco:

```bash
docker compose down -v
```

### No k3s
```bash
docker build -t trilha-app:1.0.0 projeto/
docker save trilha-app:1.0.0 | sudo k3s ctr images import -
kubectl apply -f projeto/k8s/
kubectl -n trilha rollout status deploy/app
kubectl -n trilha port-forward svc/app 8080:80
curl -s localhost:8080/notas
```

Os manifests em `projeto/k8s/` criam o namespace `trilha`, o banco (Deployment, Service e Secret `db`) e a app (ConfigMap, Secret, Deployment com 2 réplicas e Service na porta 80). A imagem não vem de um registry: ela é importada direto no containerd do k3s, por isso o `imagePullPolicy` é `IfNotPresent`.

## Decisões

**1. Validação do corpo antes de gravar.** O `texto` precisa ser uma string que não seja vazia depois de `trim()`. Um número, `null` ou um objeto sem o campo são recusados com 400 antes de chegar ao banco. Isso evita gravar lixo e deixa a regra em um único lugar.

**2. Erro de JSON separado da validação.** O `JSON.parse` fica num `try/catch` próprio, e a resposta é "JSON inválido"; a ausência de `texto` é outra mensagem. Assim quem chama sabe se mandou um corpo malformado ou um corpo bem-formado com dados faltando.

**3. Ordenação estável.** O `GET` ordena por `criada_em DESC, id DESC`. O `id` é o desempate: duas notas gravadas no mesmo instante continuam em ordem previsível.

**4. Query parametrizada em todo lugar.** O texto da nota vai para o banco como `$1`, nunca concatenado na SQL. É o que impede SQL injection pelo corpo da requisição.

**5. Ausência de banco responde 503, como `/visitas`.** Sem `DATABASE_URL`, a app sobe mas as rotas de dados respondem 503 com a mesma mensagem. Mantive o comportamento igual ao já existente, para não criar dois padrões na mesma app.

**6. `ensureSchema()` idempotente.** O `CREATE TABLE IF NOT EXISTS` roda a cada inicialização. Reiniciei a app com a tabela já existente e nada quebrou, o que importa no k3s, onde pods reiniciam.

**7. Versão em um lugar por vez, mas sincronizada.** A versão aparece em cinco pontos (`package.json`, `package-lock.json`, `compose.yaml`, ConfigMap e tag da imagem). Não há um script que sincronize isso; conferi cada um manualmente antes do commit.

## O que eu faria diferente
- **Não há limite de tamanho do corpo.** `lerCorpo` junta o corpo inteiro na memória. Um cliente pode mandar um JSON gigante. Eu colocaria um limite (por exemplo, 1 MB) e responderia 413.
- **Não há testes automatizados da API.** Testei com `curl` e com o próprio check, mas nada roda no CI sem o Docker. Eu teria escrito testes com `node --test` desde o começo, já que não exigem dependências novas.
- **A senha do banco está no repositório.** `trilha:trilha` aparece em `compose.yaml`, em `10-db.yaml` e em `20-app.yaml`. Para um curso local tudo bem, mas numa app real eu usaria um Secret gerado fora do git.
- **A versão é mantida à mão em cinco lugares.** Uma única fonte (por exemplo, ler o `package.json` no build ou um `ARG` no Dockerfile) evitaria o risco de esquecer um deles.
- **A imagem é importada manualmente no k3s.** Sem registry e sem CI, cada deploy depende de alguém rodar `docker save | k3s ctr images import`. O próximo passo natural seria um pipeline que builda e publica a imagem com a tag da versão.
- **Não há migrations.** O `CREATE TABLE IF NOT EXISTS` serve para começar, mas a próxima alteração de schema (uma coluna nova, por exemplo) não tem um caminho organizado para acontecer.
