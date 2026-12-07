# Release #664: a produção volta para a `main`, com as migrations 0069 a 0082

> **Estado: só plano. Nada daqui foi executado.**
>
> - Issue: [#664](https://github.com/autonom-ia/appsell/issues/664), P1, parte de
>   autonom-ia/maccluster#134 (fase 4 do saneamento).
> - Alvo: a `main` em `232a04f` (o SHA vale no dia; conferir que a `main` não
>   andou antes da Fase 0 e trocar `<SHA>` uma vez só).
> - Cada fase 🔴 pede o OK do Rodrigo, dado na sessão que executa, **uma ação de
>   produção por vez**. O rollback abaixo está escrito antes de começar.
> - Base: `PRODUCTION_RELEASE_APPSSELL.md`, `release-0064-api.md` (D3, túnel e
>   credencial do migrador), `release-437-correcoes-rce.md` (volta guardada em
>   arquivo) e `inventario-de-deploy.md`.

## 1. O que a leitura de 07/12/2026 mostrou (só leitura)

| Item | No ar | Observação |
|---|---|---|
| `sell-autonomia_web` | `web:3eb4280` | branch `hotfix/662-sobre-6b2b9a2`, imagem de 13/11 |
| `sell-autonomia_api` | `api:3eb4280` | idem |
| `sell-autonomia_asset-worker` | `api:efcbf8d` | branch `hotfix/660-sobre-efcbf8d`, imagem de 13/11 |
| `sell-autonomia_pdf-sandbox` | `pdf-sandbox:d5e00ec` | imagem de 01/09 |
| Banco `appsell_native_90` | `alembic_version = 0072_relatorio_de_vendas` | **com SQL de hotfix aplicado à mão** (abaixo) |
| `schema_ready()` | verdadeiro | readiness ainda na lista da 0072 |

**SQL aplicado fora do Alembic no hotfix de 13/11.** Os commits `299e2d3` e
`3eb4280` dizem que o corpo das funções foi aplicado no banco antes das imagens.
A leitura do catálogo confirma:

- `cancel_asset_upload`: corpo da 0080 (devolve `storage`, `pg_temp` no
  `search_path`);
- `create_course_lesson` e `create_course_module`: marcador
  `/* 0081: posicao livre ao criar */`;
- `create_asset_upload_intent`: marcador `/* 0082: limites de envio */` e o
  código `P4231`.

As tabelas das 0070, 0074 e 0077 não existem. Nenhuma das bases do readiness
cita 0069 ou 0080 a 0082.

## 2. Não há código do hotfix para portar

Os 11 commits que a `main` não tinha são os 7 da linha do worker (`efcbf8d`) e
os 4 do hotfix. Todos voltaram à `main` por outros PRs (#643, #646, #648, #655,
#657, #658, #660, #662).

- `git cherry -v main 3eb4280`: 4 commits já equivalentes por patch; os outros
  7 entraram com conteúdo revisado.
- Diff de árvore entre `3eb4280` e a `main`, nos 35 arquivos que o hotfix tocou:
  **só 3 diferem**, e nos três a `main` tem a versão mais nova:
  - `storage_worker.py`: a `main` tem o prazo do `INSTREAM` por conversa inteira,
    teto de 150 s (2 scans cabem na concessão de 600 s) e erro claro quando o
    arquivo some (#658 revisado). O hotfix tinha 300 s por chamada;
  - `test_storage_worker.py`: os testes desse prazo;
  - `tests/e2e/numeric-and-disabled.spec.ts`: mock com estado (#630).
- `efcbf8d` contra a `main`: as diferenças são as correções #648, #660 e #662,
  que a `main` tem e o worker não.

Conclusão: subir a `main` não tira do ar nada que roda hoje.

## 3. O que sobe

| Item | De | Para |
|---|---|---|
| Banco | `0072` + SQL de hotfix | `0082_pronto_sai_dos_abertos` |
| `api` | `api:3eb4280` | `api:<SHA>` |
| `asset-worker` | `api:efcbf8d` | `api:<SHA>` (mesma imagem) |
| `web` | `web:3eb4280` | `web:<SHA>` |
| `pdf-sandbox` | `pdf-sandbox:d5e00ec` | `pdf-sandbox:<SHA>` = a imagem da api com outra tag |
| Variáveis de ambiente | 39 / 32 / 54 / 1 nomes | **nenhuma entra nem sai** |

`APPSELL_PINNED_ORDER_SELLER_IDS` é nova e opcional: vazia, o checkout fica
como hoje. Não entra neste release.

O que muda para quem usa:

- Comprador: a aula negada passa a dizer o motivo (`buyer_access_decision`,
  #558). A função não libera nada; as `authorize_*` continuam sendo o portão.
- Todas as páginas do web ganham a CSP em modo **só-relatório** e a rota
  `/api/csp-report` (#548). Nada é bloqueado. O relato vai ao log do web em
  `warn`; a retenção lida no host é `json-file`, 3 arquivos de 10 MB por task.
- Disputa de pagamento (#542), pedido do checkout (#154) e código da compra
  (#559 B1): chegam desligados. A disputa só age em loja ligada na tabela
  `dispute_access_switch`, que nasce vazia; o pedido só para loja na env do
  piloto; o código da compra não tem rota que o chame.
- pdf-sandbox: ganha o `/watermark` (#559 A), que nenhuma rota chama ainda, e
  as dependências novas (Pillow 13, pypdf 6.21). Ele lê PDF não confiável, e por
  isso vale andar com ele.

## 4. As 7 migrations: trava, dado e volta

Cadeia: `0072 → 0069 → 0074 → 0077 → 0070 → 0080 → 0081 → 0082`, numa transação
só (`env.py`), como `appsell_owner`.

| Migration | O que faz | Trava | Dado | Volta |
|---|---|---|---|---|
| 0069 | cria `buyer_access_decision` | nenhuma relevante | não toca | desce limpa |
| 0074 | 3 tabelas novas, 2 funções novas, reescreve `apply_checkout_fulfillment` e a conciliação (mesma assinatura), amplia CHECKs | `ACCESS EXCLUSIVE` curto em `webhook_event` (4 linhas), `fulfillment_job` (4), `entitlement_grant` (4) e `buyer_entitlement` (9), com `lock_timeout 5s` | só amplia valores aceitos: as linhas atuais passam no `validate` | desce enquanto não houver disputa nem loja ligada |
| 0077 | tabela `checkout_order` e 2 funções | nenhuma em tabela existente | não toca | recusa se houver pedido gravado |
| 0070 | tabelas `purchase_code` e `watermarked_asset_copy`, 3 funções | nenhuma em tabela existente | não toca | recusa se houver código emitido |
| 0080 | corpo de `cancel_asset_upload` | `lock_timeout 5s` | não toca | volta o corpo da 0008 |
| 0081 | posição livre ao criar aula/módulo | `lock_timeout 5s` | não toca | tira o deslocamento |
| 0082 | envio pronto fora dos abertos, `P4231` | `lock_timeout 5s` | não toca | volta os limites antigos |

As 0080, 0081 e 0082 foram escritas para o hotfix: a 0080 refaz o `create or
replace` com o mesmo corpo e os mesmos grants, e a 0081 e a 0082 não fazem nada
quando acham o marcador. O efeito novo delas no banco de produção é só a lista
do readiness.

### Ensaio de 07/12, sobre o schema real

Num Postgres 17 descartável, local, com o `pg_dump --schema-only` de produção
(sem dado de cliente) e `alembic_version = 0072`:

1. `alembic upgrade head`: rc 0, as 7 em cerca de 2 s, cabeça `0082`.
2. O schema resultante, comparado com a cadeia limpa da `main` até `0082`:
   **idêntico**. As 20 linhas de diferença são parênteses em CHECK que o
   dump/restore reescreve, com a mesma semântica. Ou seja, o SQL aplicado à mão
   no hotfix é igual ao da `main`, e não há drift.
3. `alembic downgrade 0072_relatorio_de_vendas`: rc 0, **e as três funções do
   hotfix voltam ao corpo antigo**. Ver Rollback.
4. `alembic upgrade head` de novo: rc 0.

## 5. Ordem e fases

Ordem: **backup → migration → api → asset-worker → web → pdf-sandbox**.

- Migration antes do código: a api nova chama as funções da 0069 e da 0077.
- A api e o worker atuais rodam sobre o banco em 0082: nenhuma assinatura muda,
  as funções do hotfix ficam iguais, e o `schema_ready()` é uma lista que só
  cresce. A migration é um ponto de parada seguro.
- Api antes do web: a api nova só acrescenta campos, que o web atual ignora.
  O contrário (web novo sobre api velha) não foi provado.
- pdf-sandbox por último e sozinho: o novo só acrescenta rota, então vale com
  api velha e nova. Fica separado pela história de incidente do socket.

As regras de shell do host são as de `release-0064-api.md` (sem imprimir env,
DSN nem token; `sudo -n`; cada comando lido antes do próximo).

### Fase 0: leitura do dia (sem escrita)

```sh
dig +short sell.autonomia.site                     # 85.31.60.100
for s in web api asset-worker pdf-sandbox; do
  sudo docker service inspect sell-autonomia_$s \
    --format "$s {{.Spec.TaskTemplate.ContainerSpec.Image}} order={{.Spec.UpdateConfig.Order}} nenv={{len .Spec.TaskTemplate.ContainerSpec.Env}}"
done
```

Mais: `alembic current` pelo túnel em modo leitura (deve ser `0072`), os
marcadores do hotfix (consulta da seção 1), o `/health/ready` da api, e o smoke
da Hub2You (`AGENTS.md` §7), guardado para comparar depois.

### Fase 1 🔴: guardar a volta

Pasta: `/home/claudete/backups/appsell/release-664-<SHA>-<UTC>/`, modo 700.

```sh
umask 077   # o host usa 0002: sem isto as specs (que guardam env) saem 664
D=/home/claudete/backups/appsell/release-664-<SHA>-<UTC>; mkdir -p "$D"
for s in web api asset-worker pdf-sandbox; do
  sudo docker service inspect sell-autonomia_$s > "$D/spec_$s.json"
done
sudo docker save easypanel/sell-autonomia/web:3eb4280 easypanel/sell-autonomia/api:3eb4280 \
  easypanel/sell-autonomia/api:efcbf8d easypanel/sell-autonomia/pdf-sandbox:d5e00ec \
  -o "$D/rollback-images.tar"; echo "save rc=$?"
( cd "$D" && sha256sum rollback-images.tar > rollback-images.tar.sha256 && sha256sum -c rollback-images.tar.sha256 )
tar -xOf "$D/rollback-images.tar" manifest.json | jq -r '.[].RepoTags[]'   # as 4 tags, exatamente
```

As specs guardam env: conferir `stat -c '%a %n' "$D"/*` (pasta 700, arquivos 600).

### Fase 2 🔴: dump do banco

```sh
PG=$(sudo docker ps -q -f name=sell-autonomia_postgres-native-90)
( umask 077; sudo -n docker exec "$PG" pg_dump -U appsell_native_admin -Fc appsell_native_90 > "$D/appsell_native_90_pre664.dump" 2> "$D/dump.err" ); echo "pg_dump rc=$?"
test ! -s "$D/dump.err" || echo "PARAR: pg_dump escreveu em stderr"
sudo -n docker exec -i "$PG" pg_restore --list < "$D/appsell_native_90_pre664.dump" | wc -l
```

Parar se o rc não for 0, se houver stderr ou se a lista vier vazia.

### Fase 3 🔴: imagens (escreve no host)

`git archive <SHA>` → `/home/claudete/appsell-src-<SHA>`, build com
`Dockerfile.api` e `Dockerfile.web`, ambos com `--build-arg GIT_SHA=<SHA completo>`,
e o teto de build do `release-437-correcoes-rce.md`. Depois:

```sh
sudo docker tag easypanel/sell-autonomia/api:<SHA> easypanel/sell-autonomia/pdf-sandbox:<SHA>
for i in web api pdf-sandbox; do
  sudo docker image inspect easypanel/sell-autonomia/$i:<SHA> --format "$i {{index .Config.Labels \"org.opencontainers.image.revision\"}}"
done
```

Conferir que as 7 migrations estão no checkout local do mesmo SHA (D3: o
migrador roda dali, não da imagem).

### Fase 4 🔴: migration

Pelo procedimento D3 do `release-0064-api.md`: checkout limpo do SHA na máquina
de quem opera, credencial do migrador do registro privado, um túnel por
comando.

```sh
cd "$CHECKOUT/apps/api"
export PGOPTIONS="-c lock_timeout=5s -c statement_timeout=120s"
PGOPTIONS="$PGOPTIONS -c default_transaction_read_only=on" com_tunel .venv/bin/alembic current   # 0072_relatorio_de_vendas
com_tunel .venv/bin/alembic upgrade head; echo "alembic rc=$?"
PGOPTIONS="$PGOPTIONS -c default_transaction_read_only=on" com_tunel .venv/bin/alembic current   # 0082_pronto_sai_dos_abertos (head)
```

ETA: menos de 1 min. Depois: `schema_ready()` verdadeiro, os marcadores do
hotfix ainda lá, o `/health/ready` da api **atual** verde e o smoke da Hub2You
igual ao da Fase 0. Se o lock não sair em 5 s, a transação volta inteira e pode
ser repetida com novo OK.

### Fases 5 a 8 🔴: trocar os serviços, um por OK

Sempre só `--image`. A ordem de troca vem da spec (`start-first` na api e no
web, `stop-first` no worker e no sandbox); não passar `--update-order`.

```sh
sudo docker service update --image easypanel/sell-autonomia/api:<SHA> sell-autonomia_api                      # Fase 5, até ~6 min (graça 330 s)
sudo docker service update --image easypanel/sell-autonomia/api:<SHA> sell-autonomia_asset-worker             # Fase 6
sudo docker service update --image easypanel/sell-autonomia/web:<SHA> sell-autonomia_web                      # Fase 7
sudo docker service update --image easypanel/sell-autonomia/pdf-sandbox:<SHA> --no-healthcheck sell-autonomia_pdf-sandbox   # Fase 8
```

Depois de cada um: `UpdateStatus=completed`, task healthy, os **mesmos nomes**
de env (comparar nomes, não contagem), 0 linhas de `ERROR`, `Traceback`,
`FATAL` ou `panic` no log, `/health/ready` da api com banco, storage, sandbox,
antivírus e canal Financial verdadeiros, e o smoke da Hub2You igual.

### Fase 9: smoke dos fluxos principais

1. Smoke da Hub2You sem sessão (`AGENTS.md` §7), antes e depois.
2. Prova do bundle novo: o cabeçalho `Content-Security-Policy-Report-Only` na
   vitrine, que não existe hoje.
3. `sell-tester` pós-deploy, com assert duro e timeout como falha: páginas
   públicas, health, rotas sem sessão, checkout sem sessão 403, contagens de
   lojas, produtos, ofertas e entitlements iguais às de antes, banco em `0082`.
4. Os três fluxos do hotfix, com sessão de vendedor numa loja de teste: criar
   aula depois de excluir uma (sem 409), cancelar um envio (sem 401) e o 11º
   envio com os 10 anteriores prontos (aceito). Se não houver sessão de teste,
   o Rodrigo confere à mão e o registro diz isso.

## 6. Rollback, escrito antes

**Código** (qualquer fase de 5 a 8 falhou): carregar a volta do arquivo e trocar
cada serviço já trocado, no sentido inverso.

```sh
D=<a pasta de backup escrita no registro, seção 9>; test -d "$D" || echo "PARAR: pasta de backup não encontrada"
( cd "$D" && sha256sum -c rollback-images.tar.sha256 ) && sudo docker load -i "$D/rollback-images.tar"
sudo docker service update --image easypanel/sell-autonomia/pdf-sandbox:d5e00ec --no-healthcheck sell-autonomia_pdf-sandbox
sudo docker service update --image easypanel/sell-autonomia/web:3eb4280 sell-autonomia_web
sudo docker service update --image easypanel/sell-autonomia/api:efcbf8d sell-autonomia_asset-worker
sudo docker service update --image easypanel/sell-autonomia/api:3eb4280 sell-autonomia_api
```

ETA: 1 a 2 min por serviço, até ~6 min na api. Pré-aprovável pela régua de
faixa vermelha (backup feito, comando exato, ETA), com alerta logo depois.

**Banco: o código anterior roda sobre a 0082, então o banco fica.**
**Nunca `alembic downgrade` até 0072.** O ensaio mostrou que a descida devolve
`cancel_asset_upload`, `create_course_lesson`, `create_course_module` e
`create_asset_upload_intent` ao corpo anterior ao hotfix: o cancelar voltaria a
dar 401, criar aula depois de excluir voltaria a dar 409, e o envio pronto
voltaria a ocupar vaga. Além disso, a 0077 e a 0070 recusam descer depois do
primeiro pedido ou código gravado.

Se a causa for uma migration (dado errado, função quebrada): restaurar o dump
da Fase 2 num banco separado, conferir, e só então decidir o cutover, com OK.

## 7. Riscos

| Risco | Detecção | Freio |
|---|---|---|
| 0074 reescreve o fulfillment (dinheiro) | `cert_postgres` do dispatch no SHA; sem disputa e sem loja ligada o caminho é o de hoje | rollback de código; a função velha não volta sem dump |
| Lock em tabela de acesso | `lock_timeout 5s`, tabelas com até 27 linhas | a transação volta inteira |
| Texto novo da aula negada ao comprador | tester e a seção Conferir do #558 | rollback do web e da api |
| Rota pública nova `/api/csp-report` | `csp-relatorio.md`: limita tamanho e só loga `warn` | rollback do web |
| Sandbox novo no socket | `stop-first`, `--no-healthcheck`, prova do PDF pelo worker | volta para `d5e00ec` |
| Credencial do migrador (D3) fora do alcance de quem executa | Fase 4 não começa | parar antes da Fase 4: as Fases 1 a 3 não mudam nada no ar |

## 8. Os dois contêineres de preview antigos

`sell-autonomia_runtime-preview-sell-web-1` e
`sell-autonomia_runtime-preview-domain-api-1`, imagem `3649dff9`, criados em
16/07 pelo compose `sell-autonomia_runtime-preview` (Easypanel). Lido em 07/12:

- nenhuma configuração do Traefik cita o preview, e a porta 13200 escuta só em
  `127.0.0.1`: não há rota pública;
- os dois estão na rede `easypanel-sell-autonomia`, a mesma da produção, e a
  `domain-api` aponta para o Postgres legado `sell-autonomia_postgres`;
- a `domain-api` gasta cerca de 21% de CPU parada.

Proposta 🔴, em duas etapas:

1. **Parar** (volta com `docker start`): `sudo docker stop` nos dois. A política
   `unless-stopped` mantém parado depois de reinício do Docker.
2. Depois de 7 dias sem falta, **remover** pelo painel do Easypanel (nunca por
   `destroyService` na API, lição de 22/05) e apagar as imagens `3649dff9`.

O `teardown-runtime-preview.sh` exige a pasta de execução e a atestação de
julho; se elas não existirem mais no host, vale o caminho acima.

## 9. Registro do release

```text
issue: #664
pr:
merge_sha: <SHA>
ci_run: workflow_dispatch no SHA (cert_api, cert_postgres, cert_web, smoke)
previous_release: web/api 3eb4280, worker efcbf8d, sandbox d5e00ec, banco 0072 + SQL de hotfix
backup: /home/claudete/backups/appsell/release-664-<SHA>-<UTC>/ (imagens .tar + sha256, dump -Fc)
migration_head: 0082_pronto_sai_dos_abertos
web_image / api_image / worker_image / sandbox_image:
health:
smoke:
rollback_decision:
```
