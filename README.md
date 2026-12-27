# ClinicFlow API

API REST para gerenciamento de clínicas, desenvolvida com Java e Spring Boot.

O ClinicFlow é um projeto Full Stack de portfólio, cujo objetivo é demonstrar conhecimentos em desenvolvimento backend, arquitetura de software, APIs REST, persistência de dados, segurança e integração com aplicações frontend Angular.

## Tecnologias

- Java 21
- Spring Boot
- Maven
- Spring Web
- Spring Data JPA
- Spring Security
- PostgreSQL
- Flyway
- Bean Validation
- Docker
- JUnit 5

## Pré-requisitos

Antes de executar o projeto, certifique-se de possuir:

- Java JDK 21 ou superior compatível.
- Git.
- Docker e Docker Compose (para executar o PostgreSQL).
- Visual Studio Code ou IntelliJ IDEA.

## Clonando o projeto

```bash
git clone https://github.com/Francielefernandes06/ClinicFlow
cd clinicflow-api
```

## Verificando o Java

```bash
java -version
```

O projeto utiliza Java 21.

## Executando a aplicação

Dê permissão de execução ao Maven Wrapper:

```bash
chmod +x mvnw
```

Execute a aplicação:

```bash
./mvnw spring-boot:run
```

A API será iniciada, por padrão, no endereço:

```text
http://localhost:8080
```

## Autenticação inicial

Como o projeto possui Spring Security instalado, o Spring Boot disponibiliza uma autenticação temporária por padrão.

**Usuário:**

```text
user
```

**Senha:**

A senha é gerada automaticamente durante a inicialização e aparece no terminal, na mensagem:

```text
Using generated security password:
```

Essa autenticação é provisória. Posteriormente será implementado um mecanismo próprio de autenticação utilizando Spring Security e JWT.

## Estrutura inicial

```text
clinicflow-api/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/clinicflow/
│   │   │       └── ClinicflowApiApplication.java
│   │   │       └── HealthController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── .mvn/
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Funcionalidades planejadas

- Autenticação e gerenciamento de usuários.
- Cadastro e gerenciamento de pacientes.
- Cadastro de médicos e especialidades.
- Gerenciamento de agendas.
- Agendamento e cancelamento de consultas.
- Registro de atendimentos.
- Controle de permissões.
- Auditoria de operações.

## Arquitetura

O projeto utilizará uma arquitetura de monólito modular, organizada por domínios e inspirada nos princípios da Clean Architecture.

Os módulos serão organizados em:

- API: controllers e DTOs.
- Application: casos de uso.
- Domain: entidades e regras de negócio.
- Infrastructure: persistência e integrações.

## Banco de dados

O banco principal será PostgreSQL.

As migrations serão gerenciadas pelo Flyway, permitindo versionar e reproduzir a estrutura do banco.

## Testes

Para executar os testes automatizados:

```bash
./mvnw test
```

## Build

Para gerar o artefato da aplicação:

```bash
./mvnw clean package
```

## Objetivo do projeto

Desenvolver uma aplicação profissional para gestão de clínicas, utilizando boas práticas de engenharia de software, segurança, testes automatizados, documentação e integração com Angular.

Projeto desenvolvido para fins educacionais e de portfólio. Utilizar exclusivamente dados fictícios.

---

**Status:** Em desenvolvimento.

**Backend:** Java + Spring Boot.

**Frontend planejado:** Angular.

**Banco de dados:** PostgreSQL.
