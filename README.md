# Spring-Boot-JWT-Keycloak

📘 Descrição do Projeto

Esta aplicação é um exemplo de integração entre Spring Boot e Keycloak, utilizando JWT (JSON Web Tokens) para autenticação e autorização.

O objetivo é demonstrar como proteger endpoints REST com base em roles definidas no Keycloak (por exemplo: user e admin).

⚙️ Tecnologias Utilizadas

Java 17+

Spring Boot 3+

Spring Security

OAuth2 Resource Server (JWT)

Keycloak 21+

Maven

Postman / curl para testes

🧱 Estrutura do Projeto
src/
 └── main/
     ├── java/
     │   └── com.exemplo.demo/
     │       ├── config/
     │       │   └── SecurityConfig.java
     │       ├── controller/
     │       │   └── DemoController.java
     │       └── DemoApplication.java
     └── resources/
         └── application.yml

🔑 Configuração do Keycloak

Inicie o Keycloak localmente

./kc.sh start-dev


Acesse o console de administração:
http://localhost:8080/

Crie um novo Realm:

Nome: demo

Crie um Client:

Nome: spring-api

Access Type: confidential

Standard Flow Enabled: ✅

Direct Access Grants Enabled: ✅

Crie Roles no Realm:

user

admin

Crie Usuários:

user1 → role: user

admin1 → role: admin

Copie o issuer-uri do Realm:
Exemplo:

http://localhost:8080/realms/demo

🧩 Configuração do Spring Boot
📄 pom.xml (principais dependências)
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
    </dependency>
</dependencies>

⚙️ application.yml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8080/realms/demo
server:
  port: 8081

🔒 Configuração de Segurança (SecurityConfig.java)
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .requestMatchers("/admin").hasRole("admin")
                .anyRequest().authenticated()
            )
            .oauth2ResourceServer(oauth2 -> oauth2.jwt());
        return http.build();
    }
}

🌐 Endpoints REST (DemoController.java)
@RestController
public class DemoController {

    @GetMapping("/public")
    public String publico() {
        return "Acesso público";
    }

    @GetMapping("/user")
    public String usuario() {
        return "Acesso autenticado";
    }

    @GetMapping("/admin")
    public String admin() {
        return "Acesso restrito a admins";
    }
}

🧪 Testando com Postman ou curl
1️⃣ Obtenha um token JWT no Keycloak

Via endpoint de login:

curl -X POST \
  http://localhost:8080/realms/demo/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=spring-api" \
  -d "client_secret=<SEU_CLIENT_SECRET>" \
  -d "grant_type=password" \
  -d "username=admin1" \
  -d "password=123"

2️⃣ Faça requisições para a API
# Endpoint público
curl http://localhost:8081/public

# Endpoint autenticado
curl -H "Authorization: Bearer <TOKEN>" http://localhost:8081/user

# Endpoint restrito a admins
curl -H "Authorization: Bearer <TOKEN>" http://localhost:8081/admin

📜 Resultados Esperados
Endpoint	Autenticação	Role Necessária	Resposta
/public	❌ Não precisa	-	Acesso público
/user	✅ Sim	qualquer	Acesso autenticado
/admin	✅ Sim	admin	Acesso restrito a admins
🚀 Executando a Aplicação
mvn spring-boot:run


Acesse:

API: http://localhost:8081

Keycloak: http://localhost:8080

🧾 Licença

Este projeto é de uso livre para fins educacionais e demonstração.
