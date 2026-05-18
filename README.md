# Spring Boot JWT CRUD API

Spring Boot 3.x ile geliştirilmiş REST API projesi.

## Özellikler
- JWT ile kimlik doğrulama (Spring Security)
- User CRUD API (GET, POST, PUT, DELETE)
- Input validation (@Valid, @NotBlank, @Email)
- Global exception handling
- Unit testler (JUnit 5 + Mockito)
- H2 in-memory veritabanı

## Teknolojiler
- Java 17
- Spring Boot 3.3.5
- Spring Security 6
- Spring Data JPA / Hibernate
- H2 Database
- JWT (jjwt 0.12.3)
- Lombok
- Maven

## Kurulum
```bash
./mvnw spring-boot:run
```

## API Endpoints
| Method | URL | Açıklama |
|--------|-----|----------|
| POST | /auth/login | JWT token al |
| GET | /users | Tüm kullanıcılar |
| POST | /users | Kullanıcı ekle |
| PUT | /users/{id} | Kullanıcı güncelle |
| DELETE | /users/{id} | Kullanıcı sil |
