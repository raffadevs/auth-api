# 🔐 Auth API — Spring Boot + JWT

API REST de autenticação desenvolvida com **Java 17**, **Spring Boot 3** e **Spring Security**, com geração de tokens **JWT** e documentação automática via **Swagger UI**.

---

## 🚀 Tecnologias

| Tecnologia | Versão |
|---|---|
| Java | 17 |
| Spring Boot | 3.2.0 |
| Spring Security | 6.x |
| JWT (jjwt) | 0.11.5 |
| H2 Database | em memória |
| Swagger (springdoc) | 2.3.0 |
| Lombok | latest |

---

## 📋 Funcionalidades

- ✅ Registro de usuário com validação
- ✅ Login com geração de token JWT
- ✅ Proteção de rotas com Bearer Token
- ✅ Listagem de usuários autenticados
- ✅ Documentação interativa com Swagger UI
- ✅ Senhas criptografadas com BCrypt

---

## ▶️ Como executar

### Pré-requisitos
- Java 17+
- Maven 3.8+

### Passos

```bash
# Clone o repositório
git clone https://github.com/rafaelmartins/auth-api.git
cd auth-api

# Execute
./mvnw spring-boot:run
```

A API estará disponível em: `http://localhost:8080`

---

## 📖 Documentação (Swagger)

Acesse: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

---

## 🔁 Endpoints

### POST `/api/auth/register`
Registra um novo usuário.

**Body:**
```json
{
  "username": "rafael",
  "email": "rafael@email.com",
  "password": "senha123"
}
```

**Resposta:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "type": "Bearer",
  "username": "rafael",
  "email": "rafael@email.com",
  "role": "USER"
}
```

---

### POST `/api/auth/login`
Realiza login e retorna o token JWT.

**Body:**
```json
{
  "username": "rafael",
  "password": "senha123"
}
```

---

### GET `/api/auth/users` 🔒
Lista todos os usuários cadastrados.  
**Requer:** `Authorization: Bearer {token}`

---

## 🏗️ Estrutura do Projeto

```
src/main/java/com/rafael/authapi/
├── controller/
│   └── AuthController.java
├── dto/
│   └── AuthDTO.java
├── model/
│   └── User.java
├── repository/
│   └── UserRepository.java
├── security/
│   ├── JwtUtils.java
│   ├── JwtAuthFilter.java
│   ├── SecurityConfig.java
│   └── SwaggerConfig.java
└── service/
    └── AuthService.java
```

---

## 👤 Autor

**Rafael Martins** — Desenvolvedor Backend Java  
[Workana](https://www.workana.com) | [LinkedIn](https://linkedin.com/in/rafaelmartins) | [GitHub](https://github.com/rafaelmartins)
