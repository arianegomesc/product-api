# 🛒 Product API - REST CRUD com Spring Boot

API REST desenvolvida para gerenciamento de produtos, utilizando Spring Boot, JPA e PostgreSQL.  
O projeto implementa operações completas de CRUD seguindo arquitetura em camadas e boas práticas
de desenvolvimento back-end.

---

## Tecnologias Utilizadas

- Java 17+
- Spring Boot
- Spring Data JPA
- PostgreSQL
- Maven
- Insomnia (testes de API)
- Git & GitHub

---

## Funcionalidades

- ✅ Cadastrar produto
- ✅ Listar todos os produtos
- ✅ Buscar produto por ID
- ✅ Atualizar produto
- ✅ Deletar produto
- ✅ Retorno adequado de Status HTTP

---

## Estrutura do Projeto

```
com.tech.crud
│
├── controller
├── dtos
├── model
├── repositories
└── CrudApplication
```

Arquitetura organizada em camadas:

- **Controller** → Responsável pelos endpoints
- **DTOs** → Transferência de dados
- **Model** → Entidade JPA
- **Repository** → Comunicação com banco de dados

---

## ⚙️ Configuração do Banco de Dados

Certifique-se de ter o PostgreSQL instalado e rodando.

Crie o banco:

```sql
CREATE DATABASE product_api;
```

Configure o `application.properties`:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/product_api
spring.datasource.username=seu_usuario
spring.datasource.password=sua_senha
spring.jpa.hibernate.ddl-auto=update
```

---

## ▶️ Como Executar o Projeto

1️⃣ Clone o repositório:

```
git clone https://github.com/arianegomesc/product-api.git
```

2️⃣ Entre na pasta:

```
cd product-api
```

3️⃣ Execute:

```
./mvnw spring-boot:run
```

Ou execute diretamente pela IDE (IntelliJ).

---

## 🔎 Endpoints da API

| Método | Endpoint           | Descrição                  |
|--------|-------------------|----------------------------|
| GET    | /products          | Lista todos os produtos    |
| GET    | /products/{id}     | Busca produto por ID       |
| POST   | /products          | Cadastra novo produto      |
| PUT    | /products/{id}     | Atualiza produto existente |
| DELETE | /products/{id}     | Remove produto             |

---

## Testes da API

Os endpoints foram testados utilizando o **Insomnia**, validando:

- Requisições GET, POST, PUT e DELETE
- Estrutura JSON
- Códigos de status HTTP (200, 201, 404, etc.)
- Persistência correta no banco PostgreSQL

---

## Conceitos Aplicados

- API REST
- Arquitetura em camadas
- DTO Pattern
- Integração com banco relacional
- JPA / Hibernate
- Injeção de dependência
- Versionamento com Git

---

## 👩🏻‍💻 Desenvolvido por

**Ariane Gomes**  
Estudante de Tecnologia em Banco de Dados  
Foco em Back-end & Cloud Computing

---

## 🎯 Objetivo do Projeto

Projeto desenvolvido para prática e consolidação de conhecimentos em desenvolvimento back-end com Java e Spring Boot, visando preparação para oportunidades de estágio e atuação profissional na área de TI.

