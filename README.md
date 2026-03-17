# ⚙️ Config Server Repository - To-Do List Project

Este repositório centraliza todas as configurações de ambiente para o ecossistema de microsserviços do projeto **To-Do List**. Ele é consumido pelo `service-main` (Spring Cloud Config Server) para distribuir as propriedades aos demais serviços.

## 📂 Estrutura de Arquivos

O repositório utiliza a convenção de nomes do Spring Cloud Config:

* **`application.properties`**: Configurações globais compartilhadas por todos os microsserviços.
* **`service-tasks.properties`**: Configurações exclusivas do serviço de tarefas (ex: conexão com H2, logs).
* **`service-notification.properties`**: Configurações exclusivas do serviço de notificação (ex: portas, credenciais de e-mail).

## 🛠️ Como Funciona o Fluxo

1.  Os microsserviços solicitam suas configurações ao iniciar.
2.  O **Config Server** (`service-main`) clona este repositório Git.
3.  As propriedades são injetadas em tempo de execução nos serviços `tasks` e `notification`.

## 🔄 Como Atualizar Configurações

Para alterar o comportamento do sistema (ex: mudar o intervalo do `@Scheduled` ou a porta de um serviço) sem precisar recompilar o código Java:

1.  Altere o valor desejado no arquivo `.properties` correspondente neste repositório.
2.  Faça o commit e push das alterações:
    ```bash
    git add .
    git commit -m "chore: update notification interval"
    git push origin main
    ```
3.  Reinicie os microsserviços (ou use o endpoint `/actuator/refresh`) para aplicar as novas configurações.

## 🔑 Segurança e Boas Práticas

* **Centralização:** Facilita o gerenciamento de múltiplos ambientes (Dev, Test, Prod).
* **Versionamento:** Todo o histórico de mudanças nas configurações fica registrado no Git.
* **Separação:** Código (`microservices-lab-todo`) e Configuração (`config-server-todo`) vivem em repositórios distintos.

---