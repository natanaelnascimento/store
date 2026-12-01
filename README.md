# Store — gestão de loja

Aplicação full stack para apoiar as rotinas de uma loja: cadastro de produtos, clientes e usuários, registro de pedidos, configuração de descontos e definição do expediente. A interface React consome uma API REST em Java, que concentra as regras de negócio e persiste os dados.

## Visão geral

**Objetivo:** oferecer um fluxo integrado para manter cadastros e registrar pedidos de uma loja.

**Problema que busca resolver:** manter produtos, clientes, usuários, condições de desconto e pedidos coerentes entre si. O fluxo de pedidos relaciona cliente, usuário e produtos e considera as regras cadastradas para limite de crédito, quantidade de parcelas e horário de funcionamento.

## Funcionalidades

- **Produtos:** cadastro, consulta, edição, remoção e busca paginada por nome.
- **Clientes:** cadastro, consulta, edição, remoção e busca por nome. Cada cliente possui limite de crédito e limite de parcelas.
- **Pedidos:** criação, consulta, edição, remoção e filtros por cliente, usuário ou produto. Ao criar um pedido, a API usa os preços atuais dos produtos, calcula o desconto associado às parcelas e verifica os limites do cliente e o expediente configurado.
- **Descontos:** cadastro, consulta, edição, remoção e consulta por quantidade de parcelas. As faixas são usadas pelo cálculo dos pedidos.
- **Usuários:** cadastro, consulta, edição e remoção; também há alteração de senha autenticada.
- **Autenticação e acesso:** login, renovação de tokens e logout com JWT. As rotas da aplicação exigem autenticação; login e renovação são públicas. O código não define papéis ou permissões distintas por usuário: o controle é de usuário autenticado.
- **Expediente:** cadastro e manutenção dos dias e intervalos de funcionamento, consultados na validação de novos pedidos.

## Arquitetura

O frontend é uma aplicação React de página única. Seus serviços usam Axios para enviar JSON aos endpoints `/v1` e o `RequestManager` acrescenta o token de acesso às requisições e tenta renová-lo quando necessário. O backend organiza o fluxo HTTP, as regras de negócio e o acesso aos dados em camadas.

```mermaid
flowchart LR
    U[Pessoa usuária] --> UI[Frontend React]
    UI -->|HTTP REST, JSON e Bearer JWT| C[Controllers Spring MVC]
    C --> S[Services]
    S --> R[Repositories Spring Data JPA]
    R --> E[Entidades JPA]
    E --> DB[(H2 ou PostgreSQL)]
```

No backend:

- **Controllers** (`controller/v1`) expõem os recursos HTTP e convertem requisições e respostas.
- **Services** (`service` e `service/impl`) coordenam operações e regras, como cálculo de pedido, verificação de limites e autenticação.
- **Repositories** (`repository`) estendem Spring Data JPA e definem consultas de domínio.
- **Entidades** (`model/entity`) representam os dados persistidos.
- **DTOs** (`model/dto`) definem os formatos de entrada e saída da API, separados das entidades. O `ModelMapper` realiza o mapeamento usado pelos controllers; Bean Validation verifica os dados recebidos.
- **Configurações e segurança** (`configuration`, `filter`, `util`) definem CORS, OpenAPI, Spring Security e o filtro JWT. As sessões de usuário são persistidas.

## Tecnologias

| Área | Tecnologia |
| --- | --- |
| Linguagem | Java 17 |
| Backend | Spring Boot 2.6.4, Spring Web, Spring Data JPA, Spring Security e Bean Validation |
| Autenticação | JWT com JJWT 0.9.1 |
| Documentação da API | Springdoc OpenAPI UI 1.6.6 |
| Banco de dados | H2 para execução local e testes; PostgreSQL no perfil `stage` |
| Frontend | React 17.0.2, React Router 6.2.2 e Axios 0.26.1 |
| Interface | Materialize CSS 1.0.0 |
| Build | Maven Wrapper no backend e Yarn / Create React App no frontend |

As versões acima foram conferidas em `backend/pom.xml` e `frontend/package.json`.

## Execução local

### Pré-requisitos

- JDK 17.
- Node.js e Yarn para o frontend. O repositório não fixa versões dessas ferramentas.
- PostgreSQL somente se desejar executar o perfil `stage`; o perfil padrão usa H2 em memória.

### Backend com H2

Na configuração padrão, não é necessário instalar nem configurar um banco separado. O Spring Boot usa H2 em memória, cria/atualiza o esquema e carrega os dados de exemplo de `src/main/resources/data.sql`.

```bash
cd backend
./mvnw spring-boot:run
```

A API fica disponível em `http://localhost:8080`. Os dados do banco em memória são reiniciados quando a aplicação para.

### Backend com PostgreSQL (opcional)

Crie um banco PostgreSQL e configure as variáveis usadas por `application-stage.properties`. A URL deve usar o formato JDBC:

```bash
cd backend
export SPRING_PROFILES_ACTIVE=stage
export DATABASE_URL='jdbc:postgresql://localhost:5432/store'
export SPRING_DATASOURCE_USERNAME='postgres'
export SPRING_DATASOURCE_PASSWORD='sua_senha'
export CORS_ALLOWED_ORIGIN='http://localhost:3000'
./mvnw spring-boot:run
```

### Frontend

Antes de iniciar, ajuste `frontend/src/properties.json` para apontar à API local:

```json
{
  "apiBaseUrl": "http://localhost:8080"
}
```

Em outro terminal:

```bash
cd frontend
yarn install
yarn start
```

A interface abre em `http://localhost:3000`. A configuração CORS padrão do backend permite essa origem.

### Testes

Os testes automatizados existentes estão no backend, cobrindo contexto da aplicação, repositórios e serviços. Os testes de repositório e serviço selecionam o perfil `test`, que usa H2; o teste de contexto usa a configuração H2 padrão:

```bash
cd backend
./mvnw test
```

O frontend disponibiliza o script `yarn test` do Create React App. Não há arquivos de teste do frontend no código-fonte atual; o comando inicia o executor interativo do CRA.

## API

Com o backend iniciado, a interface Swagger UI está em [`http://localhost:8080/`](http://localhost:8080/) e a especificação OpenAPI em [`http://localhost:8080/v3/api-docs`](http://localhost:8080/v3/api-docs). A interface está configurada na raiz. Para explorar as rotas protegidas, autentique-se e informe o token de acesso no formato Bearer.

Os endpoints de listagem são paginados pelo Spring Data. As operações abaixo usam o prefixo `/v1`:

| Recurso | Principais endpoints |
| --- | --- |
| Autenticação | `POST /authentication/login`, `POST /authentication/refresh`, `GET /authentication/logout` |
| Produtos | `GET /products`, `GET /products/{id}`, `POST /products`, `PUT /products/{id}`, `DELETE /products/{id}`; listagem aceita `name` |
| Clientes | `GET /clients`, `GET /clients/{id}`, `POST /clients`, `PUT /clients/{id}`, `DELETE /clients/{id}`; listagem aceita `name` |
| Pedidos | `GET /orders`, `GET /orders/{id}`, `POST /orders`, `PUT /orders/{id}`, `DELETE /orders/{id}`, `GET /orders/byClient/{id}`, `GET /orders/byUser/{id}`, `GET /orders/byProduct/{id}` |
| Descontos | `GET /discounts`, `GET /discounts/{id}`, `GET /discounts/byInstallments/{installments}`, `POST /discounts`, `PUT /discounts/{id}`, `DELETE /discounts/{id}` |
| Usuários | `GET /users`, `GET /users/{id}`, `POST /users`, `PUT /users/{id}`, `PUT /users/password`, `DELETE /users/{id}`; listagem aceita `name` |
| Expediente | `GET /officeHours`, `GET /officeHours/{id}`, `GET /officeHours/byDayOfWeek/{dayOfWeek}`, `POST /officeHours`, `PUT /officeHours/{id}`, `DELETE /officeHours/{id}` |

## Organização do repositório

```text
store/
├── backend/                 # API Java/Spring Boot
│   ├── src/main/java/       # configuração, controllers, DTOs, entidades,
│   │                        # repositories, services, segurança e utilitários
│   ├── src/main/resources/  # propriedades e dados SQL
│   └── src/test/java/       # testes de contexto, repositório e serviço
└── frontend/                # aplicação React
    ├── public/              # arquivos estáticos
    └── src/
        ├── components/      # telas e componentes da interface
        ├── helpers/         # requisições, tokens, carrinho e utilitários
        └── services/        # chamadas aos recursos da API
```
