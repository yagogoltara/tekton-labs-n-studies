# Lab 01 — Tekton Fundamentals: Clone, Build and Push

## 1. Visão geral

Este laboratório tem como objetivo explorar os fundamentos do Tekton Pipelines por meio da implementação de um fluxo de integração contínua (CI) executado em um cluster Kubernetes local, utilizando Minikube.

O fluxo consiste em clonar um repositório Git, construir uma imagem Docker e publicá-la no Docker Hub, utilizando recursos nativos do Tekton e do Kubernetes.

## 2. Objetivos

- Compreender a arquitetura e o modelo de execução do Tekton.
- Criar e executar Tasks e TaskRuns.
- Compartilhar arquivos entre Steps utilizando Workspaces.
- Utilizar Sidecars para disponibilizar serviços auxiliares.
- Construir imagens utilizando Docker-in-Docker (DinD).
- Gerenciar a inicialização de Sidecars utilizando startup probes.
- Implementar autenticação nativa utilizando Secrets e ServiceAccounts.
- Publicar imagens em um Container Registry.
- Desenvolver habilidades de troubleshooting em ambientes Tekton.

## 3. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Minikube | Cluster Kubernetes local |
| Kubernetes | Orquestração de containers |
| Tekton Pipelines | Framework de CI/CD |
| Tekton CLI (tkn) | Gerenciamento e inspeção das execuções |
| Docker | Construção de imagens |
| Docker-in-Docker | Disponibilização do Docker daemon |
| Docker Hub | Armazenamento e distribuição de imagens |
| Git | Versionamento de código-fonte |

## 4. Arquitetura

O laboratório utiliza uma única Task composta por três Steps executados sequencialmente e um Sidecar responsável por disponibilizar o Docker daemon.

| Componente | Responsabilidade |
|---|---|
| clone-repo | Clonar o repositório Git |
| build-docker-image | Construir a imagem a partir do Dockerfile |
| push-docker-image | Atribuir uma tag e publicar a imagem no Docker Hub |
| docker-daemon | Disponibilizar o Docker daemon durante a execução |
| shared-workspace | Compartilhar o código-fonte entre os Steps |
| tekton-user | ServiceAccount responsável pelo contexto de autenticação |
| docker-user-pass | Secret contendo as credenciais do Docker Hub |

Todos os Steps e o Sidecar são executados dentro do mesmo Pod, criado pelo Tekton Controller a partir de um TaskRun.

### Fluxo de execução

1. O TaskRun referencia a Task e fornece as configurações necessárias para sua execução.
2. O Tekton Controller cria o Pod.
3. O Sidecar Docker-in-Docker é inicializado.
4. A startup probe verifica a disponibilidade do Docker daemon.
5. O primeiro Step clona o repositório no Workspace compartilhado.
6. O segundo Step constrói a imagem utilizando o Docker daemon.
7. O terceiro Step atribui uma tag à imagem e realiza sua publicação no Docker Hub.
8. Após a conclusão dos Steps, o Sidecar é encerrado e o status do TaskRun é atualizado.

## 5. Estrutura de arquivos

| Arquivo | Descrição |
|---|---|
| README.md | Documentação do laboratório |
| clone-and-build.yml | Definição da Task, Steps, Workspace e Sidecar |
| clone-and-build-task-run.yml | Instância de execução da Task |
| tekton-sa.yml | Definição da ServiceAccount |
| secret.yml | Modelo de Secret para autenticação no Docker Hub, sem credenciais reais |

## 6. Conceitos explorados

### 6.1. Tasks, Steps e TaskRuns

Uma Task representa uma unidade reutilizável de trabalho, composta por um ou mais Steps.

Cada Step utiliza seu próprio container, permitindo a utilização de diferentes imagens e ferramentas durante uma mesma execução.

O TaskRun representa uma instância de execução de uma Task, sendo responsável por fornecer as configurações necessárias para sua execução.

### 6.2. Workspaces

Os containers possuem filesystems isolados. Portanto, arquivos gerados por um Step não estão automaticamente disponíveis para os demais.

Para resolver esse problema, foi utilizado um Workspace denominado `shared-workspace`, montado em `/workspace/shared`.

O Workspace é declarado na Task e vinculado a um volume do tipo `emptyDir` no TaskRun.

A utilização de `emptyDir` é suficiente neste cenário, pois todos os Steps pertencem ao mesmo Pod.

Para referenciar dinamicamente o diretório de montagem, foi utilizada a variável nativa do Tekton `$(workspaces.shared-workspace.path)`.

### 6.3. Sidecars e Docker-in-Docker

Sidecars são containers auxiliares que disponibilizam serviços necessários durante a execução dos Steps.

Neste laboratório, foi utilizado um Sidecar Docker-in-Docker para disponibilizar um Docker daemon independente do container runtime do cluster.

Os Steps responsáveis pelo build e push utilizam o Docker CLI para se comunicar com o daemon através da variável de ambiente `DOCKER_HOST`, apontando para `tcp://localhost:2375`.

Como os containers pertencem ao mesmo Pod, compartilham o namespace de rede.

O conceito de Sidecars é semelhante ao de Services do GitLab CI.

### 6.4. Inicialização e disponibilidade de Sidecars

Um container em estado Running não significa necessariamente que a aplicação executada dentro dele esteja operacional.

Durante o laboratório, foi identificada uma race condition entre a inicialização do Docker daemon e a execução do Step responsável pelo build.

Inicialmente, o problema foi contornado utilizando um mecanismo de polling no script.

Posteriormente, foi adotada uma abordagem declarativa utilizando Sidecars nativos do Kubernetes em conjunto com uma `startupProbe`.

A probe utiliza o comando `docker info` para verificar se o daemon está operacional antes de liberar a inicialização dos containers subsequentes.

### 6.5. Autenticação nativa do Tekton

A autenticação no Docker Hub foi implementada utilizando os mecanismos nativos de gerenciamento de credenciais do Tekton.

Os componentes envolvidos são:

- Secret do tipo `kubernetes.io/basic-auth`.
- Annotation `tekton.dev/docker-0`.
- ServiceAccount dedicada.
- Associação da ServiceAccount ao TaskRun por meio de `serviceAccountName`.

O Tekton prepara as credenciais necessárias para que o Docker CLI consiga realizar operações autenticadas durante a execução dos Steps.

Dessa forma, não é necessário inserir credenciais diretamente nos scripts ou executar um login interativo.

É importante distinguir a autenticação em runtime dos `imagePullSecrets`, que são utilizados pelo Kubernetes para obter imagens privadas durante a inicialização dos containers.

### 6.6. Container Registry

A imagem construída é inicialmente armazenada no Docker daemon do Sidecar.

Para publicá-la no Docker Hub, é necessário atribuir uma tag que identifique o namespace e o repositório de destino.

A imagem final deste laboratório é publicada como:

`docker.io/yagoalexandre00/hello-cloud:latest`

A utilização de um mesmo Docker daemon permite que os Steps de build e push acessem a mesma imagem, sem a necessidade de compartilhá-la através do Workspace.

## 7. Pré-requisitos

- Minikube configurado e em execução.
- Kubernetes com suporte a Sidecars nativos.
- Tekton Pipelines instalado em versão compatível.
- kubectl configurado.
- Tekton CLI instalado.
- Namespace `cicd` criado.
- Conta e repositório no Docker Hub.
- Personal Access Token com permissões de leitura e escrita.
- Suporte à execução de containers privilegiados no ambiente local.

Também é necessário verificar se o suporte a Sidecars nativos está habilitado na versão do Tekton utilizada.

## 8. Execução do laboratório

Antes da execução, configure localmente o Secret com as credenciais do Docker Hub, sem versionar os valores sensíveis.

Aplique os recursos na seguinte ordem:

    kubectl create namespace cicd

    kubectl apply -f secret.yml
    kubectl apply -f tekton-sa.yml
    kubectl apply -f clone-and-build.yml
    kubectl apply -f clone-and-build-task-run.yml

Para acompanhar os recursos criados:

    kubectl get task,taskrun,pod -n cicd

Para acompanhar os logs da execução:

    tkn taskrun logs clone-and-build-task-run -n cicd -f

Para inspecionar os detalhes do TaskRun:

    kubectl describe taskrun clone-and-build-task-run -n cicd

Para realizar uma nova execução:

    kubectl delete -f clone-and-build-task-run.yml
    kubectl apply -f clone-and-build-task-run.yml

## 9. Troubleshooting e problemas encontrados

Durante o desenvolvimento deste laboratório, foram identificados e solucionados diferentes problemas relacionados ao funcionamento do Tekton e à integração com o Docker.

### 9.1. Workspace não vinculado

**Erro:**

`declared workspace "shared-workspace" is required but has not been bound`

**Causa:** o Workspace havia sido declarado na Task, mas não possuía um volume associado no TaskRun.

**Solução:** vincular o Workspace a um volume do tipo `emptyDir`.

**Aprendizado:** a declaração de um Workspace e sua vinculação ao armazenamento são responsabilidades distintas.

### 9.2. Diretório de trabalho inválido

**Erro:**

`OCI runtime create failed: Cwd must be an absolute path`

**Causa:** utilização incorreta da sintaxe de substituição de variáveis do Tekton.

Foi utilizada a expressão `${workspaces.shared-workspace.path}` em vez de `$(workspaces.shared-workspace.path)`.

**Solução:** corrigir a sintaxe da variável.

**Aprendizado:** as variáveis do Tekton são processadas pelo controller e possuem uma sintaxe diferente das variáveis convencionais do Shell.

### 9.3. Docker daemon indisponível

**Erro:**

`Cannot connect to the Docker daemon at unix:///var/run/docker.sock`

**Causa:** o container responsável pelo build possuía apenas o Docker CLI, sem acesso a um Docker daemon.

**Solução:** implementar um Sidecar Docker-in-Docker e configurar a variável `DOCKER_HOST`.

**Aprendizado:** o Docker possui uma arquitetura cliente-servidor. A presença do Docker CLI não garante a disponibilidade de um mecanismo de build.

### 9.4. Race condition durante a inicialização do Sidecar

**Erro:**

`Cannot connect to the Docker daemon at tcp://localhost:2375`

**Causa:** o Step de build tentava acessar o Docker daemon antes de sua inicialização completa.

**Solução:** utilizar Sidecars nativos do Kubernetes e uma startup probe para verificar a disponibilidade do daemon.

**Aprendizado:** o estado Running de um container não representa necessariamente a disponibilidade da aplicação.

### 9.5. Falha durante o build da aplicação

**Erro:**

`sh: 1: vite: not found`

**Causa:** as dependências da aplicação Node.js não haviam sido instaladas durante a construção da imagem.

**Solução:** instalar as dependências antes de executar o build da aplicação.

**Aprendizado:** distinguir falhas da infraestrutura de CI/CD de falhas relacionadas à construção da própria aplicação.

### 9.6. Falha de autenticação no Docker Hub

**Erro:**

`denied: requested access to the resource is denied`

**Causa:** incompatibilidade entre a chave de autenticação gerada pelo Tekton e a chave utilizada pelo Docker CLI para localizar as credenciais do Docker Hub.

A annotation inicialmente utilizada foi:

`tekton.dev/docker-0: https://docker.io`

**Solução:** utilizar o endereço de autenticação esperado pelo Docker CLI:

`tekton.dev/docker-0: https://index.docker.io/v1/`

**Aprendizado:** além de disponibilizar credenciais válidas, é necessário garantir que a ferramenta consumidora consiga localizá-las corretamente.

## 10. Considerações de segurança

Este laboratório foi desenvolvido exclusivamente para fins educacionais em um ambiente Kubernetes local.

A implementação possui algumas limitações que devem ser consideradas antes de sua utilização em produção:

- O Sidecar Docker-in-Docker utiliza um container privilegiado.
- A comunicação com o Docker daemon ocorre sem TLS.
- O Docker daemon não deve ser exposto publicamente.
- Credenciais e tokens não devem ser versionados no Git.
- Tokens devem possuir apenas as permissões necessárias.
- Kubernetes Secrets não são necessariamente criptografados em repouso.
- As versões do Docker CLI e do daemon devem ser atualizadas e alinhadas.
- O uso exclusivo da tag `latest` dificulta a rastreabilidade e a reprodução de deployments.
- As credenciais associadas à ServiceAccount podem ficar disponíveis para múltiplos Steps da Task.

Em ambientes de produção, alternativas como Buildah e BuildKit, além de mecanismos mais restritivos de gerenciamento de credenciais, devem ser avaliadas.

## 11. Resultados

Ao final do laboratório, foi possível implementar e validar:

- [x] Criação e execução de Tasks e TaskRuns.
- [x] Compartilhamento de arquivos utilizando Workspaces.
- [x] Substituição de variáveis nativas do Tekton.
- [x] Clone de repositórios Git.
- [x] Utilização de Sidecars.
- [x] Inicialização declarativa do Docker daemon.
- [x] Construção de imagens Docker.
- [x] Autenticação utilizando Secrets e ServiceAccounts.
- [x] Publicação de imagens no Docker Hub.

## 12. Próximos passos

Nos próximos laboratórios, a implementação será evoluída para explorar:

- Parametrização de Tasks utilizando Params.
- Eliminação de valores hardcoded.
- Utilização de Results para comunicação de informações.
- Modularização do fluxo em Tasks independentes.
- Orquestração utilizando Pipelines e PipelineRuns.
- Compartilhamento de arquivos entre Pods utilizando PVCs.
- Tratamento de falhas, retries e timeouts.
- Integração com Tekton Triggers e Argo CD.

## 13. Referências

### Tekton

- [Tekton — Overview](https://tekton.dev/docs/concepts/overview/)
- [Tekton — Tasks](https://tekton.dev/docs/pipelines/tasks/)
- [Tekton — TaskRuns](https://tekton.dev/docs/pipelines/taskruns/)
- [Tekton — Workspaces](https://tekton.dev/docs/pipelines/workspaces/)
- [Tekton — Specifying Sidecars](https://tekton.dev/docs/pipelines/tasks/#specifying-sidecars)
- [Tekton — Authentication at Run Time](https://tekton.dev/docs/pipelines/auth/)
- [Tekton — Variable Substitutions](https://tekton.dev/docs/pipelines/variables/)
- [Tekton — Additional Configuration Options](https://tekton.dev/docs/pipelines/additional-configs/)

### Kubernetes

- [Kubernetes — Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Kubernetes — Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Kubernetes — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes — ServiceAccounts](https://kubernetes.io/docs/concepts/security/service-accounts/)
- [Kubernetes — Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)

### Docker

- [Docker — Overview](https://docs.docker.com/get-started/docker-overview/)
- [Docker — Image Build](https://docs.docker.com/reference/cli/docker/image/build/)
- [Docker — Image Tag](https://docs.docker.com/reference/cli/docker/image/tag/)
- [Docker — Image Push](https://docs.docker.com/reference/cli/docker/image/push/)
- [Docker — Personal Access Tokens](https://docs.docker.com/security/access-tokens/)
- [Docker — CLI Configuration](https://docs.docker.com/reference/cli/docker/)

---

**Status:** Concluído.

**Ambiente:** Kubernetes local — Minikube.

**Finalidade:** Estudo de Tekton, CI/CD e Platform Engineering.