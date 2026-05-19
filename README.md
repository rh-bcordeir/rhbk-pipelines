# rhbk-pipelines

Pipeline Tekton (OpenShift Pipelines) que automatiza o build da imagem do Red Hat
Build of Keycloak (RHBK) e a atualização dos manifestos GitOps consumidos pelo Argo CD.

## Visão geral

O fluxo de ponta a ponta envolve **3 repositórios**:

| Repositório | Função |
|-------------|--------|
| `rhbk-pipelines` (este repo) | Definições da pipeline, triggers, secrets e tasks |
| `rhbk-images` | `Dockerfile` da imagem usada pela instância Keycloak |
| `rhbk-gitops` | Charts/values Helm — uma Application Argo para o **operator** e outra para o objeto **Keycloak** |

Fluxo da pipeline (`rhbk-pipeline-dev`):

```
push no rhbk-images
   │
   ▼  (GitHub webhook → EventListener → TriggerTemplate → PipelineRun)
clone-image-repo  ──►  build-and-push-image  ──►  create-env-tag
                                                       │
clone-gitops-repo ──►  patch-values-file ──► push-to-gitops-repo
   │
   ▼  Argo CD detecta o commit em rhbk-gitops e sincroniza operator + Keycloak
```

A pipeline:
1. Clona o `rhbk-images` e faz `buildah build` da imagem.
2. Faz push para o Quay em `:<ENVIRONMENT>` e cria a tag imutável `:<ENVIRONMENT>-<commit>`.
3. Clona o `rhbk-gitops`, atualiza o campo `.image` em `values/<ENVIRONMENT>.yaml` (via `yq`) e faz commit/push.
4. O Argo CD aplica o operator e o objeto Keycloak apontando para a nova imagem.

> O `ENVIRONMENT` é derivado da branch que recebeu o push (CEL interceptor):
> `master → prd`, `hml → hml`, qualquer outra → `dev`. O `EventListener` deste
> repo só dispara em pushes na branch `dev`.

---

## Pré-requisitos

- Cluster OpenShift com acesso de admin (`oc login`).
- Operator **Red Hat OpenShift Pipelines** instalado (fornece Tekton + Triggers + as
  ClusterTasks `git-clone`, `buildah`, `skopeo-copy`, `git-cli` no namespace
  `openshift-pipelines`).
- Operator **Red Hat OpenShift GitOps** (Argo CD) instalado.
- Conta no [quay.io](https://quay.io) com os repositórios `rhbk`, `yq` e `git`.
- Service account do **Red Hat Customer Portal / Registry** com token para
  `registry.redhat.io` ([criar aqui](https://access.redhat.com/terms-based-registry/)).
- Token de acesso do GitHub (PAT) com permissão de `repo` no `rhbk-gitops`.
- `oc`, `git` e `base64` instalados localmente.

---

## Passo a passo

### 1. Criar o namespace

```bash
oc new-project rhbk-pipeline
```

> Todos os manifestos deste repo usam o namespace `rhbk-pipeline`. Se você quiser
> outro nome, ajuste o campo `namespace:` em todos os YAMLs antes de aplicar.

### 2. Criar os secrets de registry

#### 2.1 Pull secret do registry da Red Hat

Edite o comando em [secret-registry-redhat-pull-secret.yaml](secret-registry-redhat-pull-secret.yaml)
preenchendo `--docker-username` e `--docker-password` com as credenciais da sua
service account e execute:

```bash
oc create secret docker-registry redhat-registry-secret \
  --docker-server=registry.redhat.io \
  --docker-username='<service-account-username>' \
  --docker-password='<service-account-token>' \
  --docker-email='seu-email@redhat.com' \
  -n rhbk-pipeline
```

#### 2.2 Pull secret do Quay

Faça login no Quay e gere o `dockerconfigjson` codificado:

```bash
oc create secret docker-registry quay-secret \
  --docker-server=quay.io \
  --docker-username='<usuario-quay>' \
  --docker-password='<token-quay>' \
  --docker-email='seu-email@quay' \
  -n rhbk-pipeline
```

#### 2.3 Secret combinado usado pelo `buildah` (`docker-all-registries-secret`)

A task `build-and-push-image` monta o workspace `dockerconfig` a partir do secret
**`docker-all-registries-secret`** (ver `rhbk-pipeline-dev-trigger-template.yaml`).
Esse secret precisa conter as credenciais **do Quay e do registry.redhat.io juntas**,
porque o build puxa a imagem base da Red Hat e empurra o resultado para o Quay.

Use [combined.json](combined.json) como modelo — preencha os campos `auth`
(`echo -n 'usuario:senha' | base64`), `username`, `password` e `email` de cada
registry. Depois crie o secret:

```bash
oc create secret generic docker-all-registries-secret \
  --from-file=.dockerconfigjson=combined.json \
  --type=kubernetes.io/dockerconfigjson \
  -n rhbk-pipeline
```

> `quay.json` e `redhat.json` são apenas os fragmentos individuais, caso você
> prefira gerar/validar cada um separadamente. **Não comite credenciais reais
> nesses arquivos.**

### 3. Criar o secret do GitHub (push no rhbk-gitops)

A task `push-to-gitops-repo` precisa autenticar para fazer `git push` no
`rhbk-gitops`. Edite [secret-github.yaml](secret-github.yaml) e:

- coloque o token (PAT) no campo `password` e o usuário no campo `username`;
- corrija a indentação para que `annotations` fique **dentro de `metadata`**:

```yaml
kind: Secret
apiVersion: v1
metadata:
  name: secret-github-pipeline
  namespace: rhbk-pipeline
  annotations:
    tekton.dev/git-0: 'https://github.com'
stringData:
  username: rh-bcordeir
  password: '<github-token>'
type: kubernetes.io/basic-auth
```

```bash
oc apply -f secret-github.yaml
```

### 4. Associar os secrets à service account `pipeline`

A pipeline e o EventListener rodam com a service account `pipeline` (criada
automaticamente pelo operator de Pipelines no namespace). Vincule os secrets:

```bash
oc secrets link pipeline secret-github-pipeline -n rhbk-pipeline
oc secrets link pipeline quay-secret redhat-registry-secret --for=pull -n rhbk-pipeline
```

### 5. Publicar as imagens auxiliares (`yq` e `git`)

A pipeline referencia duas imagens no seu Quay:

- `quay.io/<seu-usuario>/yq:latest` — usada pela task `patch-values-file`;
- `quay.io/<seu-usuario>/git:latest` — usada pela task `push-to-gitops-repo`.

Faça o build/push delas para o seu Quay (ou ajuste os defaults dos params
`YQ_IMAGE` e `GIT_IMAGE` em [rhbk-pipeline-dev.yaml](rhbk-pipeline-dev.yaml) para
imagens públicas equivalentes — ex.: `mikefarah/yq` e `alpine/git`).

### 6. Ajustar os valores específicos do seu ambiente

Em [rhbk-pipeline-dev.yaml](rhbk-pipeline-dev.yaml), revise os `defaults` dos params:

- `GITOPS_GIT_URL` → URL do seu `rhbk-gitops`
- `IMAGE_GIT_URL` → URL do seu `rhbk-images`
- `IMAGE_QUAY_URL` → `quay.io/<seu-usuario>/rhbk`
- `YQ_IMAGE` / `GIT_IMAGE` → imagens do passo 5

E na task `push-to-gitops-repo` ajuste `GIT_USER_NAME` e `GIT_USER_EMAIL`.

### 7. Aplicar a Task customizada e a Pipeline

```bash
oc apply -f yq.yaml
oc apply -f rhbk-pipeline-dev.yaml
```

### 8. Aplicar os recursos de Trigger

```bash
oc apply -f rhbk-pipeline-dev-trigger-template.yaml
oc apply -f rhbk-pipeline-binding.yaml
oc apply -f rhbk-pipeline-dev-event-listener.yaml
```

### 9. Expor o EventListener

O arquivo [rhbk-pipeline-dev-event-listener-route.yaml](rhbk-pipeline-dev-event-listener-route.yaml)
tem um `host` fixo de um cluster sandbox. **Atualize o `host`** para o domínio de
apps do seu cluster (ou remova a linha `host:` para o OpenShift gerar um
automaticamente) e aplique:

```bash
oc apply -f rhbk-pipeline-dev-event-listener-route.yaml
oc get route rhbk-pipeline-dev-event-listener-route -n rhbk-pipeline -o jsonpath='{.spec.host}'
```

### 10. Configurar o webhook no GitHub (`rhbk-images`)

No repositório `rhbk-images` → **Settings → Webhooks → Add webhook**:

- **Payload URL**: `https://<host-da-route-do-passo-9>`
- **Content type**: `application/json`
- **Events**: apenas `push`

> Lembre-se: o `EventListener` deste repo filtra por `body.ref == .../dev`, ou
> seja, só dispara para pushes na branch **`dev`** do `rhbk-images`.

### 11. Preparar os repositórios de imagem e GitOps

- **`rhbk-images`**: deve conter um `Dockerfile` na raiz (a task `buildah` usa
  `DOCKERFILE=./Dockerfile` e `CONTEXT=.`).
- **`rhbk-gitops`**: deve conter `values/dev.yaml` (e `values/hml.yaml`,
  `values/prd.yaml` conforme os ambientes), cada um com um campo `image:` — é
  esse campo que a task `patch-values-file` sobrescreve com a tag imutável.

### 12. Criar as Applications no Argo CD

Os manifestos das duas Applications estão na pasta [argo/](argo/):

- [argo/rhbk-operator-application.yaml](argo/rhbk-operator-application.yaml) —
  instala o `rhbk-operator` (Namespace + OperatorGroup + Subscription).
  Usa `values/dev-operator.yaml` (`deployOperator: true`). `sync-wave: 0`.
- [argo/rhbk-application.yaml](argo/rhbk-application.yaml) — cria o CR `Keycloak`
  + Service + Route. Usa `values/dev.yaml` (`deployOperator: false`), cujo campo
  `image` é atualizado pela pipeline. `sync-wave: 1`.

Ambas usam o mesmo chart Helm na raiz do `rhbk-gitops` (branch `master`) e
selecionam operator vs. instância pelo flag `deployOperator` no values file.

O template da Route no `rhbk-gitops` define `spec.host` explicitamente, o que
exige uma permissão extra (`routes/custom-host`) para a service account do Argo.
Aplique o RBAC **antes** das Applications:

```bash
oc apply -f argo/argocd-route-custom-host-rbac.yaml
oc apply -f argo/rhbk-operator-application.yaml
oc apply -f argo/rhbk-application.yaml
```

> Sem o RBAC, o sync da Application `rhbk` falha com:
> `you do not have permission to set the host field of the route`.

> A Application `rhbk` usa `SkipDryRunOnMissingResource=true` porque a CRD
> `Keycloak` só passa a existir depois que o operator instala o CSV — sem isso o
> primeiro sync falharia no dry-run. O `retry` cobre a janela até o operator subir.
>
> Revise antes de aplicar: `repoURL` (seu fork do `rhbk-gitops`), o namespace de
> destino (`rhbk-dev`) e, se necessário, o `project` do Argo.

---

## Testando

```bash
git -C /caminho/rhbk-images checkout dev
git -C /caminho/rhbk-images commit --allow-empty -m "trigger pipeline"
git -C /caminho/rhbk-images push origin dev
```

Acompanhe a execução:

```bash
oc get pipelinerun -n rhbk-pipeline -w
tkn pipelinerun logs --last -f -n rhbk-pipeline
```

Ao final, verifique o commit gerado em `rhbk-gitops` e a sincronização no Argo CD.

---

## Resumo dos arquivos

| Arquivo | Descrição |
|---------|-----------|
| `rhbk-pipeline-dev.yaml` | Definição da Pipeline (6 tasks) |
| `yq.yaml` | Task customizada que aplica `yq` no values do GitOps |
| `rhbk-pipeline-dev-trigger-template.yaml` | TriggerTemplate — cria o PipelineRun |
| `rhbk-pipeline-binding.yaml` | TriggerBinding — extrai params do payload |
| `rhbk-pipeline-dev-event-listener.yaml` | EventListener — recebe o webhook, filtra branch |
| `rhbk-pipeline-dev-event-listener-route.yaml` | Route que expõe o EventListener |
| `secret-github.yaml` | Secret de autenticação no GitHub |
| `secret-quay.yaml` | Modelo de pull secret do Quay |
| `secret-registry-redhat-pull-secret.yaml` | Comando para o pull secret do registry.redhat.io |
| `combined.json` / `quay.json` / `redhat.json` | Modelos de `dockerconfigjson` |

> ⚠️ Os arquivos `*.json` e `secret-*.yaml` são **modelos**. Não comite tokens,
> senhas ou `auth` reais — considere adicioná-los ao `.gitignore`.
