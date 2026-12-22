# Gerenciador de Tarefas

API de lista de tarefas em Java com Spring Boot. Cada pessoa cria uma conta e só vê e altera as próprias tarefas. É um projeto de back-end, sem telas.

## O que a API faz

- Cria usuários e guarda a senha com hash BCrypt.
- Pede login (HTTP Basic) em todas as rotas de tarefas.
- Cria, lista e altera tarefas.
- Recusa datas no passado, início depois do término e título com mais de 50 caracteres.
- Na alteração, muda só os campos enviados e mantém os outros.

## Feito com

Java 17, Spring Boot 3, Spring Data JPA, banco H2 em memória, Lombok e BCrypt.

## Rotas

| Método | Rota | Login | O que faz |
| --- | --- | --- | --- |
| `POST` | `/users/` | Não | Cria um usuário |
| `POST` | `/tasks/` | Sim | Cria uma tarefa |
| `GET` | `/tasks/` | Sim | Lista as tarefas de quem fez o login |
| `PUT` | `/tasks/{id}` | Sim | Altera uma tarefa sua |

A barra no fim de `/users/` e `/tasks/` faz parte da rota.

## Como rodar

Você só precisa do Java 17. O Maven vem com o projeto.

```bash
git clone https://github.com/Renan-Dante/Sistema-Gerenciador_de_Tarefas.git
cd Sistema-Gerenciador_de_Tarefas
```

No Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

No Linux ou macOS:

```bash
sh mvnw spring-boot:run
```

A API abre em `http://localhost:8080`. O banco fica na memória: ao parar a aplicação, os dados somem.

## Exemplo de uso

Os comandos abaixo são para Bash. Crie um usuário:

```bash
curl -X POST http://localhost:8080/users/ \
  -H "Content-Type: application/json" \
  -d '{"name": "Maria", "userName": "maria", "password": "senha-de-teste"}'
```

Crie uma tarefa com esse login. As datas precisam estar no futuro:

```bash
curl -X POST http://localhost:8080/tasks/ \
  -u maria:senha-de-teste \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Estudar SQL",
    "description": "Praticar JOIN",
    "priority": "ALTA",
    "startAt": "2030-01-10T09:00:00",
    "endAt": "2030-01-10T10:00:00"
  }'
```

Liste as tarefas:

```bash
curl -u maria:senha-de-teste http://localhost:8080/tasks/
```

## Onde está cada coisa

O código fica em [`src/main/java/br/com/renandante/todolist`](src/main/java/br/com/renandante/todolist):

- `task`: tarefas e suas regras
- `user`: usuários
- `filter`: conferência do login antes das rotas de tarefas
- `errors`: resposta para dados inválidos

## Situação

Projeto de estudo. Ainda não tem rota para excluir tarefas.
