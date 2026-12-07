# EaseHC API

API REST do **EaseHC**, sistema de agendamento de consultas médicas. Permite cadastrar pacientes e médicos, agendar, remarcar e cancelar consultas, e consultar especialidades e locais de atendimento.

Projeto do Challenge FIAP (Análise e Desenvolvimento de Sistemas). O front-end que consome esta API está em [fiap-challenge-easehc-sprint5-frontend](https://github.com/samaravilela/fiap-challenge-easehc-sprint5-frontend).

## Tecnologias

- Java 11+
- JAX-RS com Jersey 2.35 e servidor Jetty embarcado
- Jackson para JSON
- Oracle Database (JDBC)
- Maven
- Docker

## Arquitetura

A aplicação é organizada em camadas:

| Camada | Pacote | Responsabilidade |
|---|---|---|
| Resource | `br.com.fiap.resource` | Endpoints REST |
| Service | `br.com.fiap.service` | Regras de negócio e validações |
| DAO | `br.com.fiap.model.dao` | Acesso ao banco Oracle |
| DTO | `br.com.fiap.model.dto` | Objetos de transferência de dados |

O banco tem 9 tabelas, criadas pelo script [`database_schema.sql`](./database_schema.sql).

## Endpoints

URL base local: `http://localhost:8080/api`

| Recurso | Caminho |
|---|---|
| Pacientes | `/pacientes` |
| Médicos | `/medicos` |
| Consultas | `/consultas` |
| Especialidades | `/especialidades` |
| Localizações | `/localizacoes` |
| Saúde da API | `/health` |

Cada recurso oferece as operações de listagem, busca por ID, criação, atualização e remoção. A lista completa, com exemplos de requisição, está no [GUIA_COMPLETO.md](./GUIA_COMPLETO.md).

Regras das consultas:

- No `POST /consultas`, informe paciente, especialidade, data e horário, duração, status e prioridade. Médico e localização são opcionais; se omitidos, são definidos pela disponibilidade.
- O `PUT /consultas/{id}` só altera consultas com status Agendada; nos demais casos retorna erro 422.

## Como executar

### Pré-requisitos

- Java 11 ou superior
- Maven 3.6 ou superior
- Acesso a um banco Oracle

### 1. Banco de dados

Execute o script `database_schema.sql` no seu banco Oracle.

### 2. Credenciais

A conexão lê o usuário e a senha de variáveis de ambiente:

```bash
export DB_USERNAME=seu_usuario
export DB_PASSWORD=sua_senha
```

### 3. Compilar e iniciar

```bash
mvn clean package
java -jar target/easehc-api.jar
```

A porta padrão é 8080 e pode ser alterada pela variável de ambiente `PORT`. Mais detalhes em [COMO_EXECUTAR_API.md](./COMO_EXECUTAR_API.md).

### Com Docker

```bash
docker build -t easehc-api .
docker run -p 8080:8080 -e DB_USERNAME=seu_usuario -e DB_PASSWORD=sua_senha easehc-api
```

## Equipe

- Samara Vilela de Oliveira
- Felipe Conte Ferreira
- Altamir Lima

Projeto desenvolvido para fins educacionais na FIAP.
