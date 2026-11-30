# API REST — Gestão de Clientes, Produtos e Pedidos

API back-end desenvolvida em Java com Spring Boot para o gerenciamento completo (CRUD) de clientes, produtos e pedidos, com persistência em banco de dados relacional MySQL.

## Tecnologias Utilizadas

- **Java 21**
- **Spring Boot** (Spring Web & Spring Data JPA)
- **Maven** (Gerenciamento de dependências)
- **MySQL** (Banco de dados relacional)
- **Postman** (Testes de endpoints)

## Estrutura do Projeto

O projeto segue a arquitetura em camadas dentro do pacote `com.example.back`:

```text
src/main/
├── java/com/example/back/
│   ├── controller/       # Endpoints REST e mapeamento das rotas HTTP
│   │   ├── ClienteController.java
│   │   ├── PedidoController.java
│   │   └── ProdutoController.java
│   ├── model/            # Entidades JPA que representam as tabelas do banco
│   ├── repository/       # Interfaces Spring Data JPA para acesso aos dados
│   └── BackApplication.java
└── resources/
    └── application.properties.exemplo
```

## Como Executar o Projeto

### Pré-requisitos
- JDK 21 instalado
- MySQL Server em execução
- Maven (ou utilizar o wrapper `./mvnw` incluso no projeto)

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/IpsilonGe/back
   
   cd back
   ```

2. **Configure o banco de dados:**
   - Crie um banco de dados no MySQL.
   - Copie o arquivo `src/main/resources/application.properties.exemplo` e renomeie a cópia para `application.properties`.
   - Preencha a URL do banco, usuário e senha no arquivo `application.properties`.

3. **Execute a aplicação:**
   - Pelo **Eclipse**: clique com o botão direito em `BackApplication.java` > `Run As` > `Java Application`.
   - Pelo **Terminal**:
     ```bash
     ./mvnw spring-boot:run
     ```

A API ficará disponível em `http://localhost:8080`.

## Documentação dos Endpoints

### Produtos (`/produtos`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/produtos` | Cadastra um novo produto |
| `GET` | `/produtos` | Lista todos os produtos |
| `GET` | `/produtos/{id}` | Busca um produto pelo ID |
| `PUT` | `/produtos/{id}` | Atualiza um produto existente |
| `DELETE` | `/produtos/{id}` | Remove um produto pelo ID |

**Exemplo de corpo (JSON) para `POST` e `PUT`:**
```json
{
  "nome": "Teclado Mecânico",
  "preco": 250.00,
  "estoque": 15
}
```

---

### Pedidos (`/pedidos`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/pedidos` | Cria um novo pedido |
| `GET` | `/pedidos` | Lista todos os pedidos |
| `GET` | `/pedidos/{id}` | Busca um pedido pelo ID |
| `PUT` | `/pedidos/{id}` | Atualiza um pedido existente |
| `DELETE` | `/pedidos/{id}` | Remove um pedido pelo ID |

**Exemplo de corpo (JSON) para `POST` e `PUT`:**
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 2
}
```

---

### Clientes (`/clientes`)

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/clientes` | Cadastra um novo cliente |
| `GET` | `/clientes` | Lista todos os clientes |
| `GET` | `/clientes/{id}` | Busca um cliente pelo ID |
| `PUT` | `/clientes/{id}` | Atualiza um cliente existente |
| `DELETE` | `/clientes/{id}` | Remove um cliente pelo ID |

*(Ajuste o JSON de exemplo de acordo com os atributos definidos na classe `Cliente.java`.)*

## Autor

Desenvolvido por **Yuri Gabriel**.

## Documentação do Trabalho

- [Acessar PDF do trabalho](./docs/Trabalho_Backend.pdf)
