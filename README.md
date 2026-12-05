# 🏥 Clínica HM: Backend

API REST do sistema de **prontuário eletrônico** da Clínica HM. Ela cuida das regras de negócio, da persistência e da segurança dos dados de pacientes, médicos e prontuários.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.1-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)
![License](https://img.shields.io/badge/licen%C3%A7a-MIT-green)

> Projeto acadêmico (Ciência da Computação, UnP). O frontend em React/TypeScript está em **[cliente-hm-front](https://github.com/sf-silvaneto/cliente-hm-front)**.

## ✨ Funcionalidades

- 🔐 **Autenticação e autorização** com Spring Security + JWT: login, registro e recuperação de senha de administradores
- 👤 **Pacientes**: CRUD com validação de CPF/e-mail, alergias e comorbidades
- 🩺 **Médicos**: CRUD com validação de CRM e ativação/inativação
- 📋 **Prontuários**:
  - criados automaticamente no primeiro registro
  - registros de consultas, exames, procedimentos e encaminhamentos
  - busca detalhada e troca do médico responsável

## 🛠️ Tecnologias

Java 17 · Spring Boot 3.1 · Spring Security · Spring Data JPA (Hibernate) · JJWT · ModelMapper · MySQL · Maven

## 🏗️ Arquitetura

```
src/main/java/com/main/
├── api/
│   ├── controller/   # Endpoints REST (Administrador, Paciente, Médico, Prontuário)
│   ├── model/        # DTOs de entrada e saída
│   └── exception/    # Tratamento global de erros
├── domain/
│   ├── entity/       # Entidades JPA
│   ├── repository/   # Repositórios Spring Data
│   └── service/      # Regras de negócio
├── config/           # Segurança, JWT e CORS
├── mapper/           # Conversão entidade ↔ DTO
└── util/
```

## 🚀 Como executar

Pré-requisitos: **Java 17**, **Maven** e um **MySQL** rodando.

Defina as variáveis de ambiente (nunca coloque valores reais no código):

```bash
export DB_URL=jdbc:mysql://localhost:3306/clinica_hm
export DB_USERNAME=seu_usuario
export DB_PASSWORD=sua_senha
export JWT_SECRET=uma_chave_longa_e_aleatoria
```

```bash
mvn spring-boot:run
```

A API sobe em `http://localhost:8080`.

## 👤 Autor

**Silvestre Fernandes**: [LinkedIn](https://www.linkedin.com/in/silvestrefernandes/) · [GitHub](https://github.com/sf-silvaneto)

Licença [MIT](./LICENSE).
