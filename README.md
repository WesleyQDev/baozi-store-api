# Baozi Store API

API REST desenvolvida em Java com Spring Boot para controle básico de clientes, produtos e pedidos da loja fictícia **Baozi Store** (venda de pão chinês), como atividade prática da disciplina de Desenvolvimento Web Back-End (Bacharelado em Engenharia de Software - UNINTER).

## Tecnologias Utilizadas

- Java 17
- Spring Boot 4.2.0
- Spring Web (REST / MVC)
- Spring Data JPA
- H2 Database (persistência em arquivo local)
- Maven

## Estrutura do Projeto

```text
src/main/java/com/uninter/baozistoreapi/
├── BaoziStoreApiApplication.java
├── controller/
│   ├── ClienteController.java
│   ├── PedidoController.java
│   └── ProdutoController.java
├── model/
│   ├── Cliente.java
│   ├── Pedido.java
│   └── Produto.java
└── repository/
    ├── ClienteRepository.java
    ├── PedidoRepository.java
    └── ProdutoRepository.java
```

## Como Executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/WesleyQDev/baozi-store-api.git
   cd baozi-store-api
   ```

2. Execute a aplicação com o Maven Wrapper:
   - **Windows (PowerShell/CMD):**
     ```bash
     .\mvnw.cmd spring-boot:run
     ```
   - **Linux/macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```

3. A API ficará disponível em `http://localhost:8080`.

### Console do Banco H2

Com a aplicação em execução, o console web do H2 pode ser acessado em `http://localhost:8080/h2-console`:

- **JDBC URL:** `jdbc:h2:file:./data/baozi_store_db`
- **User Name:** `sa`
- **Password:** *(em branco)*

## Endpoints da API

### Clientes (`/clientes`)

| Método | Rota | Descrição | Retorno |
| :--- | :--- | :--- | :--- |
| `POST` | `/clientes` | Cadastra um novo cliente | `201 Created` |
| `GET` | `/clientes` | Lista todos os clientes | `200 OK` |
| `GET` | `/clientes/{id}` | Consulta um cliente por ID | `200 OK` / `404 Not Found` |
| `PUT` | `/clientes/{id}` | Atualiza os dados de um cliente | `200 OK` / `404 Not Found` |
| `DELETE` | `/clientes/{id}` | Remove um cliente por ID | `204 No Content` / `404 Not Found` |

### Produtos (`/produtos`)

| Método | Rota | Descrição | Retorno |
| :--- | :--- | :--- | :--- |
| `POST` | `/produtos` | Cadastra um novo produto | `201 Created` |
| `GET` | `/produtos` | Lista todos os produtos | `200 OK` |
| `GET` | `/produtos/{id}` | Consulta um produto por ID | `200 OK` / `404 Not Found` |
| `PUT` | `/produtos/{id}` | Atualiza os dados de um produto | `200 OK` / `404 Not Found` |
| `DELETE` | `/produtos/{id}` | Remove um produto por ID | `204 No Content` / `404 Not Found` |

### Pedidos (`/pedidos`)

| Método | Rota | Descrição | Retorno |
| :--- | :--- | :--- | :--- |
| `POST` | `/pedidos` | Registra um novo pedido | `201 Created` |
| `GET` | `/pedidos` | Lista todos os pedidos | `200 OK` |
| `GET` | `/pedidos/{id}` | Consulta um pedido por ID | `200 OK` / `404 Not Found` |
| `PUT` | `/pedidos/{id}` | Atualiza os dados de um pedido | `200 OK` / `404 Not Found` |
| `DELETE` | `/pedidos/{id}` | Remove um pedido por ID | `204 No Content` / `404 Not Found` |

## Exemplos de Requisições (JSON)

**POST `/clientes`**
```json
{
  "nome": "Wesley Queiroz Alencar - 5241199",
  "clienteDesde": "2026-11-27"
}
```

**POST `/produtos`**
```json
{
  "nome": "Pão Chinês Baozi Tradicional",
  "preco": 12.50,
  "estoque": true
}
```

**POST `/pedidos`**
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```

## Autor

**Wesley Queiroz Alencar** - RU: 5241199
