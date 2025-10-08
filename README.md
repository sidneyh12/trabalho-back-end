````markdown
# 💻 desenvolvimento-web-backend

API RESTful desenvolvida em **Java com Spring Boot** para o gerenciamento de tarefas, utilizando **MySQL** e **Spring Data JPA**.  
Permite **criar, listar, atualizar e excluir** tarefas de maneira prática e organizada.

---

## 📘 Sobre o Projeto

O objetivo deste projeto é criar uma API RESTful para gerenciamento de tarefas com os seguintes campos:

- 📝 **Nome da tarefa**  
- 📅 **Data de entrega**  
- 👤 **Responsável pela tarefa**

A aplicação segue os princípios da arquitetura **REST**, com endpoints bem definidos e integração com o banco de dados relacional **MySQL**.

---

## ⚙️ Funcionalidades

- ✅ Cadastrar novas tarefas  
- 🔍 Listar todas as tarefas  
- 📖 Consultar tarefa por ID  
- ✏️ Atualizar tarefa existente  
- ❌ Remover tarefa

---

## 🧩 Tecnologias Utilizadas

- **Java 17**  
- **Spring Boot**  
- **Spring Data JPA**  
- **MySQL**  
- **Postman** ou **Insomnia** para testes  
- Padrão **RESTful**

---

## 🚀 Como Executar o Projeto

### 1️⃣ Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/desenvolvimento-web-backend.git
cd desenvolvimento-web-backend
````

### 2️⃣ Configurar o Banco de Dados MySQL

Crie o banco de dados:

```sql
CREATE DATABASE trabalho_uninter;
```

O arquivo `application.properties` já está configurado:

```
spring.application.name=TrabalhoUninter
spring.datasource.url=jdbc:mysql://localhost:3306/trabalho_uninter
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
```

> ⚠️ Ajuste o **usuário** e **senha** conforme sua instalação do MySQL.

### 3️⃣ Executar a Aplicação

Via terminal:

```bash
./mvnw spring-boot:run
```

Ou execute a classe principal diretamente pelo seu **IDE** (IntelliJ, Eclipse, VS Code, etc).

---

## 🧪 Testando a API

Você pode testar os endpoints usando **Postman**, **Insomnia** ou o **navegador**:

### 🔹 Listar todas as tarefas

```
GET http://localhost:8080/tarefas
```

### 🔹 Criar uma nova tarefa

```
POST http://localhost:8080/tarefas
```

**Body (JSON):**

```json
{
  "nome": "Estudar Spring Boot",
  "dataEntrega": "2025-12-12",
  "responsavel": "Sidney"
}
```

### 🔹 Buscar tarefa por ID

```
GET http://localhost:8080/tarefas/{id}
```

### 🔹 Atualizar tarefa

```
PUT http://localhost:8080/tarefas/{id}
```

**Body (JSON):**

```json
{
  "nome": "Atualizar documentação",
  "dataEntrega": "2025-12-12",
  "responsavel": "Sidney Gadelha"
}
```

### 🔹 Excluir tarefa

```
DELETE http://localhost:8080/tarefas/{id}
```

---

## 🗒️ Observações

* Certifique-se de que o **MySQL** esteja ativo antes de iniciar a aplicação.
* O arquivo `trabalho_uninter.sql` com o script do banco está localizado na raiz do projeto.

---

## 🎓 Créditos

Projeto desenvolvido para a disciplina de **Desenvolvimento Web Backend** — UNINTER.

```
```
