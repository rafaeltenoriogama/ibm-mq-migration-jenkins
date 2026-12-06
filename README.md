![Display screen page](./resources/readme_cover.png)

# IBM MQ Migration Lab

Recreate an **IBM MQ queue manager's object definitions** in another container and follow the migration in **Jenkins** or from the terminal. The lab provides three source and destination pairs for practicing the migration of queues, channels, topics, and other MQ objects.

[![IBM MQ](https://img.shields.io/badge/IBM%20MQ-0F62FE?style=for-the-badge)](https://www.ibm.com/products/mq)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)](https://docs.ansible.com/)

[How it works](#how-it-works) · [Jenkins pipeline](#jenkins-pipeline) · [Run from the terminal](#run-from-the-terminal) · [Verify the migration](#verify-the-migration)

## How it works

| Component | Role in the lab |
| --- | --- |
| **IBM MQ** | Runs the queue managers that own the messaging objects. Each source loads sample definitions at startup. Its corresponding destination receives those definitions during the migration. |
| **Docker Compose** | Starts six IBM MQ containers and runs Jenkins through a separate Compose file. The MQ containers use the `icr.io/ibm-messaging/mq:latest` image. |
| **Ansible** | Selects the container pair and object types, runs MQ commands inside the containers, and transfers the definition files. |
| **Jenkins** | Provides a web interface for choosing parameters, running the playbook, and reviewing build history and logs. It connects to the lab's Docker daemon through the host socket. |

| Queue manager | Source | Destination |
| --- | --- | --- |
| `QM_PROD1` | `OLD_SERVER1` | `NEW_SERVER1` |
| `QM_PROD2` | `OLD_SERVER2` | `NEW_SERVER2` |
| `QM_PROD3` | `OLD_SERVER3` | `NEW_SERVER3` |

1. **Export.** On the source, `dmpmqcfg` writes one `.mqsc` file per selected object type.
2. **Transfer.** Ansible uses `docker cp` to copy the files from the source into `/tmp/mq_lab_transfer` in the environment running the playbook. It then copies them into `/tmp/mq_incoming` on the destination.
3. **Apply.** On the destination, `runmqsc` reads the files and applies the definitions to the queue manager.

The playbook covers queues (`queue`), channels (`channel`), topics (`topic`), subscriptions (`sub`), listeners (`listener`), and authentication information objects (`authinfo`). Queued messages and channel authentication rules (`CHLAUTH`) are outside the automated migration's scope.

![IBM MQ Console showing the objects managed by the QM1 queue manager](https://developer.ibm.com/developer/default/tutorials/mq-setting-up-using-ibm-mq-console/images/queue-manager-2026.png)

*Example queue manager view from the official [IBM MQ Console tutorial](https://developer.ibm.com/learningpaths/ibm-mq-badge/setup-use-ibm-mq-console/).*

## Jenkins pipeline

```mermaid
flowchart LR
    A["Build with Parameters"] --> B["Prepare Ansible"]
    B --> C["List lab containers"]
    C --> D["Run the migration"]
    D --> E["Console Output"]
```

The [Jenkinsfile](./jenkins-integrations/Jenkinsfile) installs the `community.docker` collection, lists running containers with `docker ps`, and calls the playbook with the selected filters. Jenkins runs one build at a time and records the output in **Console Output**.

![Jenkins Stage View showing build history and stage results](https://www.jenkins.io/doc/book/resources/pipeline-as-code/pipeline-workflow-big-responsive.png)

*Example screenshot from the [Jenkins Stage View documentation](https://www.jenkins.io/doc/book/pipeline/pipeline-as-code/). The diagram above shows this lab's pipeline.*

1. Start the MQ containers from the root of the repository.

   ```bash
   docker compose -f mq-docker-lab/docker-compose.yml up -d
   ```

2. Follow the [Jenkins setup guide](./jenkins-integrations/README.md) to configure the Docker group ID, start Jenkins, and create a **Pipeline script from SCM** job. Use this repository's URL, the `main` branch, and `jenkins-integrations/Jenkinsfile` as the script path.
3. Under **Build with Parameters**, select a queue manager in `QM_FILTER`. Leave `OBJECT_FILTER` blank to include every supported object type, or enter a comma-separated list such as `queue,channel`.
4. Click **Build** and follow the export, transfer, and apply steps in **Console Output**.

## Run from the terminal

With the MQ containers running, use Docker with Compose and Ansible with the `community.docker` collection. Run the following commands from the repository root.

```bash
ansible-galaxy collection install community.docker
cd mq-docker-lab/ansible-test
ansible-playbook playbook.yml -e "qm_filter=QM_PROD3" -e "object_filter=queue,channel"
```

Omit `object_filter` to include every supported object type. Omit `qm_filter` to process all three pairs. The container mapping and object types are defined in [group_vars/all.yml](./mq-docker-lab/ansible-test/group_vars/all.yml).

## Verify the migration

Compare the local queues for `QM_PROD3` on the source and destination. After migrating queues, expect to see definitions such as `QM_PROD3.BATCH.IN` and `QM_PROD3.BATCH.OUT` on the destination.

```bash
docker exec -i OLD_SERVER3 runmqsc QM_PROD3 <<<'DISPLAY QLOCAL(QM_PROD3.*)'
docker exec -i NEW_SERVER3 runmqsc QM_PROD3 <<<'DISPLAY QLOCAL(QM_PROD3.*)'
```

For other object types, review the `runmqsc` results in the build or terminal log and inspect the definitions on the destination queue manager.

## Guides and files

- [Docker lab guide](./mq-docker-lab/README.md) and [sample MQSC definitions](./mq-docker-lab/mqsc-init/).
- [Jenkins setup guide](./jenkins-integrations/README.md) and [Ansible playbook](./mq-docker-lab/ansible-test/playbook.yml).
- [IBM MQ 9.2 to 9.3.0.21 upgrade runbook](./resources/ibm_mq_9.2_to_9.3.0.21_runbook.html) for upgrading an IBM MQ installation on Linux. The lab practices copying object definitions between containers that start from the same image.
- [MIT License](./LICENSE).

By Rafael Gama.
