# Store API

API REST da aplicação Store, desenvolvida em Java 17 e Spring Boot 2.6.4. O backend gerencia produtos, clientes, pedidos, descontos, usuários e horários de funcionamento. A implementação está organizada em controllers, services, repositories, DTOs e entidades JPA.

Para a visão geral da aplicação full stack e do frontend, consulte o [README principal](../README.md).

## Tecnologias

- Java 17 e Spring Boot 2.6.4.
- Spring Web, Spring Data JPA, Spring Security e Bean Validation.
- JWT por meio da biblioteca JJWT 0.9.1.
- Springdoc OpenAPI UI 1.6.6.
- H2 na configuração padrão e PostgreSQL no perfil `stage`.
- Maven Wrapper para execução e testes.

## Executar localmente

É necessário ter JDK 17 instalado. A configuração padrão usa H2 em memória, sem precisar instalar um banco separado. Ao iniciar, carrega os dados de exemplo de `src/main/resources/data.sql`.

```bash
./mvnw spring-boot:run
```

A API inicia na porta padrão `8080`. A documentação Swagger UI pode ser acessada em [`http://localhost:8080/`](http://localhost:8080/) e a especificação JSON em [`http://localhost:8080/v3/api-docs`](http://localhost:8080/v3/api-docs).

### PostgreSQL

Para usar PostgreSQL, crie um banco e configure o perfil `stage`. Essa configuração lê `DATABASE_URL` e `CORS_ALLOWED_ORIGIN`; as credenciais também podem ser fornecidas pelas propriedades padrão do Spring Boot.

```bash
export SPRING_PROFILES_ACTIVE=stage
export DATABASE_URL='jdbc:postgresql://localhost:5432/store'
export SPRING_DATASOURCE_USERNAME='postgres'
export SPRING_DATASOURCE_PASSWORD='sua_senha'
export CORS_ALLOWED_ORIGIN='http://localhost:3000'
./mvnw spring-boot:run
```

## Estrutura

- `src/main/java/dev/natanael/store/controller/v1`: endpoints HTTP versionados em `/v1`.
- `service` e `service/impl`: contratos e regras de negócio; o serviço de pedidos calcula valores e verifica parcelas, crédito e expediente.
- `repository`: interfaces Spring Data JPA e consultas específicas.
- `model/dto`: objetos de requisição e resposta, distintos das entidades.
- `model/entity`: entidades JPA que representam os dados persistidos.
- `configuration`, `filter` e `util`: CORS, segurança, OpenAPI, validação de JWT e contexto da sessão.
- `exception` e `exception/handler`: exceções de domínio e conversão de erros para respostas HTTP.
- `src/main/resources`: configurações por perfil e scripts SQL.
- `src/test/java`: testes automatizados de contexto, repositórios e serviços.

Os controllers validam os DTOs de entrada e delegam aos services; os services aplicam as regras e acessam os repositories. O `ModelMapper` auxilia na conversão entre DTOs e entidades.

## Recursos da API

Todos os caminhos abaixo são relativos à raiz da API e usam o prefixo `/v1`.

| Recurso | Rotas |
| --- | --- |
| Autenticação | `POST /authentication/login`, `POST /authentication/refresh`, `GET /authentication/logout` |
| Produtos | `GET /products`, `GET /products/{id}`, `POST /products`, `PUT /products/{id}`, `DELETE /products/{id}` |
| Clientes | `GET /clients`, `GET /clients/{id}`, `POST /clients`, `PUT /clients/{id}`, `DELETE /clients/{id}` |
| Pedidos | `GET /orders`, `GET /orders/{id}`, `POST /orders`, `PUT /orders/{id}`, `DELETE /orders/{id}`, filtros `/orders/byClient/{id}`, `/orders/byUser/{id}` e `/orders/byProduct/{id}` |
| Descontos | `GET /discounts`, `GET /discounts/{id}`, `GET /discounts/byInstallments/{installments}`, `POST /discounts`, `PUT /discounts/{id}`, `DELETE /discounts/{id}` |
| Usuários | `GET /users`, `GET /users/{id}`, `POST /users`, `PUT /users/{id}`, `PUT /users/password`, `DELETE /users/{id}` |
| Expediente | `GET /officeHours`, `GET /officeHours/{id}`, `GET /officeHours/byDayOfWeek/{dayOfWeek}`, `POST /officeHours`, `PUT /officeHours/{id}`, `DELETE /officeHours/{id}` |

As listagens retornam páginas Spring Data. Os filtros por nome estão disponíveis em produtos, clientes e usuários. A API exige um token de acesso JWT no cabeçalho `Authorization: Bearer <token>` para rotas autenticadas; login e renovação do token são públicos. A configuração não atribui permissões diferentes por papel.

## Testes

Os testes de repositório e serviço selecionam o perfil `test`, com H2 em memória; o teste de contexto usa a configuração H2 padrão. Execute a suíte com:

```bash
./mvnw test
```
