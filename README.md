# Store

Aplicação de loja com API em Java e Spring Boot e interface em React.

| Diretório | Componente |
| --- | --- |
| `backend/` | API REST, configuração do banco de dados e testes |
| `frontend/` | Interface web e cliente da API |

## Desenvolvimento local

Com Java 17 e Maven, inicie a API na porta 8080. O perfil padrão usa H2.

```sh
cd backend
mvn spring-boot:run
```

Na sua cópia local, ajuste `apiBaseUrl` em `frontend/src/properties.json` para
`http://localhost:8080`. Depois, a partir da raiz do repositório, inicie a
interface com Node.js e Yarn Classic.

```sh
cd frontend
yarn install --frozen-lockfile
yarn start
```

A interface fica disponível em `http://localhost:3000`. Execute `mvn test`
em `backend/` para rodar os testes da API e `yarn build` em `frontend/`
para gerar o build da interface.
