![Display screen page](./resources/readme_cover.png)

# IBM MQ Migration Lab

Recrie a configuração de um **Queue Manager IBM MQ** em outro container e acompanhe a migração pelo **Jenkins** ou pelo terminal. O laboratório usa três pares de origem e destino para praticar a migração de definições de objetos, como filas, canais e tópicos.

[![IBM MQ](https://img.shields.io/badge/IBM%20MQ-0F62FE?style=for-the-badge)](https://www.ibm.com/products/mq)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](https://docs.ansible.com/)

[Como funciona](#como-funciona) · [Pipeline Jenkins](#pipeline-jenkins) · [Execução pelo terminal](#execução-pelo-terminal) · [Validação](#validação)

## Como funciona

| Componente | Papel no laboratório |
| --- | --- |
| **IBM MQ** | Hospeda os Queue Managers, que gerenciam os objetos de mensageria. Cada origem recebe definições de exemplo na inicialização. O destino correspondente recebe essas definições durante a migração. |
| **Docker Compose** | Sobe os seis containers IBM MQ e, em um Compose separado, o Jenkins. Os containers MQ usam a imagem `icr.io/ibm-messaging/mq:latest`. |
| **Ansible** | Seleciona o par de containers e os tipos de objeto. Executa os comandos MQ dentro dos containers via Docker e transfere os arquivos entre origem e destino. |
| **Jenkins** | Oferece uma interface para escolher os parâmetros, chamar o playbook e consultar o histórico e os logs de cada execução. Acessa o mesmo daemon Docker do laboratório pelo socket do host. |

| Queue Manager | Origem | Destino |
| --- | --- | --- |
| `QM_PROD1` | `OLD_SERVER1` | `NEW_SERVER1` |
| `QM_PROD2` | `OLD_SERVER2` | `NEW_SERVER2` |
| `QM_PROD3` | `OLD_SERVER3` | `NEW_SERVER3` |

1. **Exportar.** Na origem, `dmpmqcfg` gera um arquivo `.mqsc` por tipo de objeto selecionado.
2. **Transferir.** O Ansible usa `docker cp` para copiar os arquivos da origem para `/tmp/mq_lab_transfer` no ambiente que executa o playbook. Em seguida, envia os arquivos para `/tmp/mq_incoming` no destino.
3. **Aplicar.** No destino, `runmqsc` lê os arquivos e aplica as definições ao Queue Manager.

O playbook cobre filas (`queue`), canais (`channel`), tópicos (`topic`), subscrições (`sub`), listeners (`listener`) e objetos de autenticação (`authinfo`). O escopo se limita às definições desses objetos. Mensagens nas filas e regras de acesso por IP (`CHLAUTH`) ficam fora da migração automatizada.

[![Ilustração do IBM MQ](https://www.ibm.com/content/dam/worldwide-content/creative-assets/s-migr/ul/g/15/63/ibm-mq-leadspace.png/_jcr_content/renditions/cq5dam.web.1280.1280.jpeg)](https://www.ibm.com/products/mq)

## Pipeline Jenkins

```mermaid
flowchart LR
    A["Build with Parameters"] --> B["Preparar Ansible"]
    B --> C["Conferir containers do lab"]
    C --> D["Migrar"]
    D --> E["Console Output"]
```

O [Jenkinsfile](./jenkins-integrations/Jenkinsfile) instala a coleção `community.docker`, lista os containers ativos com `docker ps` e chama o playbook com os filtros escolhidos. A etapa de conferência exibe os containers no log. O job exibe o resultado no **Console Output** e executa um build por vez.

![Exemplo da interface Stage View do Jenkins com o histórico e o resultado de cada etapa](https://www.jenkins.io/doc/book/resources/pipeline-as-code/pipeline-workflow-big-responsive.png)

*Captura de exemplo da documentação do [Jenkins Stage View](https://www.jenkins.io/doc/book/pipeline/pipeline-as-code/). O job deste laboratório usa as etapas do diagrama acima.*

1. Suba os containers MQ a partir da raiz do repositório.

   ```bash
   docker compose -f mq-docker-lab/docker-compose.yml up -d
   ```

2. Siga o [guia de instalação do Jenkins](./jenkins-integrations/README.md) para configurar o GID do grupo Docker, iniciar o serviço e criar o job **Pipeline script from SCM**. Use a URL deste repositório, a branch `main` e o caminho `jenkins-integrations/Jenkinsfile`.
3. Em **Build with Parameters**, escolha um Queue Manager em `QM_FILTER`. Deixe `OBJECT_FILTER` em branco para aplicar todos os tipos previstos no playbook ou informe uma lista como `queue,channel`.
4. Clique em **Build** e acompanhe a exportação, a cópia e a aplicação pelo **Console Output**.

## Execução pelo terminal

Com os containers MQ ativos, use Docker Desktop ou Docker Engine com Compose e Ansible com a coleção `community.docker`. Rode os comandos abaixo a partir da raiz do repositório.

```bash
ansible-galaxy collection install community.docker
cd mq-docker-lab/ansible-test
ansible-playbook playbook.yml -e "qm_filter=QM_PROD3" -e "object_filter=queue,channel"
```

Omitir `object_filter` aplica todos os tipos previstos. Omitir `qm_filter` no terminal processa os três pares. Os nomes dos containers e os tipos de objeto ficam em [group_vars/all.yml](./mq-docker-lab/ansible-test/group_vars/all.yml).

## Validação

No cenário de exemplo, compare as filas locais de `QM_PROD3` na origem e no destino. Depois da migração, filas como `QM_PROD3.BATCH.IN` e `QM_PROD3.BATCH.OUT` devem aparecer no destino.

```bash
docker exec -i OLD_SERVER3 runmqsc QM_PROD3 <<<'DISPLAY QLOCAL(QM_PROD3.*)'
docker exec -i NEW_SERVER3 runmqsc QM_PROD3 <<<'DISPLAY QLOCAL(QM_PROD3.*)'
```

Para os demais tipos, confira o resultado de `runmqsc` no log da execução e consulte as definições no Queue Manager de destino.

## Guias e arquivos

- [Laboratório Docker](./mq-docker-lab/README.md) e [definições MQSC de exemplo](./mq-docker-lab/mqsc-init/).
- [Configuração do Jenkins](./jenkins-integrations/README.md) e [playbook Ansible](./mq-docker-lab/ansible-test/playbook.yml).
- [Runbook de atualização do IBM MQ 9.2 para 9.3.0.21](./resources/ibm_mq_9.2_to_9.3.0.21_runbook.html). Referência para atualizar uma instalação IBM MQ em Linux. O laboratório exercita a cópia de definições entre containers que partem da mesma imagem.
- [Licença MIT](./LICENSE).

Por Rafael Gama.
