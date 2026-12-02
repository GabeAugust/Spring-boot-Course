# Cadastro de Ninjas

API REST para cadastrar, consultar, editar e remover ninjas, com persistência em banco de dados.

## Tecnologias

- Java 17
- Spring Boot 3.5.7 (Spring Web e Spring Data JPA)
- H2 Database
- Flyway
- Lombok
- Maven (Maven Wrapper)

## Como rodar

### Pré-requisitos

- JDK 17 ou superior
- Não é necessário instalar o Maven. O projeto usa o Maven Wrapper (`mvnw`).

### Variáveis de ambiente

A aplicação lê os dados de conexão do banco a partir destas variáveis:

| Variável | Descrição | Exemplo |
|---|---|---|
| `DATABASE_URL` | URL JDBC do banco H2 | `jdbc:h2:file:./data/ninjas` |
| `DATABASE_USERNAME` | Usuário do banco | `sa` |
| `DATABASE_PASSWORD` | Senha do banco | (vazio) |

### Comandos

Linux ou macOS:

```bash
export DATABASE_URL=jdbc:h2:file:./data/ninjas
export DATABASE_USERNAME=sa
export DATABASE_PASSWORD=
export SPRING_FLYWAY_ENABLED=false
./mvnw spring-boot:run
```

Windows (PowerShell):

```powershell
$env:DATABASE_URL="jdbc:h2:file:./data/ninjas"
$env:DATABASE_USERNAME="sa"
$env:DATABASE_PASSWORD=""
$env:SPRING_FLYWAY_ENABLED="false"
.\mvnw.cmd spring-boot:run
```

A API fica disponível em `http://localhost:8080`.
O console do H2 fica em `http://localhost:8080/h2-console`.

> **Observação:** a migração `V2__Add_rank_tb_cadastro.sql` altera a tabela `tb_ninjas`, mas ainda não existe uma migração `V1` que crie essa tabela. Por isso, em um banco novo, o Flyway falha. Com `SPRING_FLYWAY_ENABLED=false`, o Hibernate cria as tabelas (`ddl-auto=update`).

## Endpoints

### Ninjas

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/boasvindas` | Retorna uma mensagem de boas-vindas |
| `POST` | `/ninja` | Cadastra um ninja |
| `GET` | `/ninja` | Lista todos os ninjas |
| `GET` | `/ninja/{id}` | Busca um ninja pelo id |
| `PATCH` | `/ninja/{id}` | Atualiza um ninja pelo id |
| `DELETE` | `/ninja/{id}` | Remove um ninja pelo id |

Exemplo de corpo para `POST /ninja`:

```json
{
  "nome": "Naruto Uzumaki",
  "email": "naruto@konoha.com",
  "idade": 17
}
```

### Missões (em desenvolvimento)

As rotas abaixo já existem, mas ainda retornam valores fixos e não acessam o banco.

| Método | Rota |
|---|---|
| `POST` | `/missoes` |
| `GET` | `/missoes` |
| `GET` | `/missoes/{id}` |
| `PUT` | `/missoes/{id}` |
| `DELETE` | `/missoes/{id}` |

## O que aprendi

- Organizar uma API em camadas: controller, service e repository.
- Mapear entidades e relacionamentos com JPA (`@ManyToOne` e `@OneToMany` entre ninjas e missões).
- Versionar o banco de dados com migrações do Flyway e configurar a conexão por variáveis de ambiente.
