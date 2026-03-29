# Digital Store - Backend

API backend construída para o gerenciamento completo de um e-commerce digital, com foco em produtos, autenticação de usuários e carrinhos de compra.

---

## Visão Geral

Este repositório implementa uma API RESTful em Node.js e Express, com banco de dados relacional via Sequelize.
A solução abrange autenticação JWT, operações CRUD para produtos e gerenciamento de carrinhos, respeitando padrões de organização de código e boas práticas de desenvolvimento backend.

---

## Autor

- Desenvolvido por: **Pedro Renan**
- Função: Criador e mantenedor do projeto

---

## Tecnologias

- Node.js 20.x (ou compatível)
- Express 5.x
- Sequelize ORM
- PostgreSQL
- JSON Web Tokens (JWT)
- bcryptjs (hash de senhas)
- Swagger (documentação de API)

---

## Principais Funcionalidades

1. Autenticação e autorização de usuários (JWT)
2. Gestão de usuários (registro, login, roles)
3. Gestão completa de produtos (CRUD)
4. Gestão de categorias
5. Carrinho de compras com adição e exclusão de itens
6. Validação básica de entrada e tratamento de erros

---

## Endpoints Expostos

### Usuário
- `POST /api/users/register` - registra novo usuário
- `POST /api/users/login` - faz login e emite JWT
- `GET /api/users` - lista usuários (requer autenticação/role)

### Produtos
- `GET /api/products` - lista todos os produtos
- `GET /api/products/:id` - busca produto por ID
- `POST /api/products` - cria produto
- `PUT /api/products/:id` - atualiza produto
- `DELETE /api/products/:id` - remove produto

### Categorias
- `GET /api/categories` - lista categorias
- `POST /api/categories` - cria categoria
- `PUT /api/categories/:id` - atualiza categoria
- `DELETE /api/categories/:id` - remove categoria

### Carrinho
- `POST /api/carts` - cria carrinho
- `GET /api/carts/:id` - consulta carrinho por ID
- `POST /api/carts/:cid/products/:pid` - adiciona produto ao carrinho

---

## Estrutura de Diretórios

- `src/app.js` - configurações do Express
- `src/server.js` - inicialização do servidor
- `src/controllers/` - lógica de controle de rotas
- `src/routes/` - definição de rotas
- `src/models/` - definição de modelos Sequelize
- `src/services/` - regras de negócio
- `src/middleware/` - middlewares de autenticação e erro
- `src/config/database.js` - configuração do banco de dados

---

## Instalação e Execução

1. Clonar o repositório:

```bash
git clone https://github.com/raphimw2e/digital-store-backend.git
cd digital-store-backend
```

2. Instalar dependências:

```bash
npm install
```

3. Configurar variáveis de ambiente (criar `.env`):

- `DATABASE_URL` (ou parâmetros separados `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME`)
- `JWT_SECRET`
- `PORT` (opcional, padrão 3000)

4. Executar migrations (se aplicável):

```bash
npx sequelize-cli db:migrate
```

5. Iniciar aplicação:

```bash
npm start
```

---

## Testes

Executar suíte de testes com Jest e Supertest:

```bash
npm test
```

---

## Boas Práticas Recomendadas

- Usar variáveis de ambiente para credenciais e segredos
- Adicionar validação de entrada e sanitização de dados
- Implementar tratamento robusto de erros e logs
- Versionar a API (ex.: `/api/v1`)

---

## Melhorias Futuras

- Upload de imagens de produtos
- Integração com gateways de pagamento
- Filtragem avançada e paginação de recursos
- Dashboard administrativo
- Deploy em container Docker / Kubernetes

---

## Licença
MIT
