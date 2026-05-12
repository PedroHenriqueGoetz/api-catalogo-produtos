# Catálogo de Produtos — API REST

Projeto back-end desenvolvido com Node.js e MongoDB, voltado ao gerenciamento de produtos com suporte a atributos dinâmicos via modelo de documentos NoSQL. Desenvolvido como trabalho prático da disciplina de desenvolvimento back-end.

## Stack utilizada

- **Node.js** com framework **Express**
- **MongoDB Atlas** + **Mongoose** para persistência
- **JSON Web Token (JWT)** para controle de acesso
- **bcryptjs** para criptografia de senhas
- **helmet** — cabeçalhos de segurança HTTP
- **express-mongo-sanitize** — proteção contra NoSQL Injection
- **express-rate-limit** — limitação de requisições

## Instalação e execução

**Pré-requisitos:** Node.js 18 ou superior e acesso a um banco MongoDB (local ou Atlas)

```bash
# 1. Clonar o projeto
git clone https://github.com/PedroHenriqueGoetz/api-catalogo-produtos.git
cd api-catalogo-produtos

# 2. Instalar as dependências
npm install

# 3. Criar o arquivo de ambiente
cp .env.example .env
# Preencha o .env com suas credenciais antes de continuar

# 4. Iniciar o servidor
npm run dev
```

## Configuração do ambiente

Crie um arquivo `.env` na raiz do projeto com base no `.env.example`:

```
PORT=3000
MONGO_URI=sua_string_de_conexao_aqui
JWT_SECRET=uma_chave_secreta_forte
JWT_EXPIRES_IN=7d
```

## Rotas disponíveis

### Auth

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| POST | /api/v1/auth/register | Cadastro de novo usuário |
| POST | /api/v1/auth/login | Login e geração do token |
| GET | /api/v1/auth/me | Dados do usuário autenticado |

### Produtos

| Método | Endpoint | Requer token | Descrição |
|--------|----------|--------------|-----------|
| GET | /api/v1/products | não | Listagem de produtos |
| GET | /api/v1/products/:id | não | Detalhes de um produto |
| POST | /api/v1/products | sim | Cadastrar produto |
| PUT | /api/v1/products/:id | sim | Atualizar produto |
| DELETE | /api/v1/products/:id | admin | Remover produto |

Para rotas protegidas, envie o header:

```
Authorization: Bearer <seu_token>
```

### Parâmetros de busca (GET /products)

| Parâmetro | Exemplo | Descrição |
|-----------|---------|-----------|
| category | ?category=eletronicos | Filtra por categoria |
| minPrice / maxPrice | ?minPrice=100&maxPrice=500 | Faixa de preço |
| search | ?search=notebook | Busca por nome |
| page / limit | ?page=1&limit=10 | Paginação |

## Exemplos de requisição

**Registrar usuário:**
```json
POST /api/v1/auth/register
{
  "name": "Pedro",
  "email": "pedro@email.com",
  "password": "senhaSegura123"
}
```

**Cadastrar produto:**
```json
POST /api/v1/products
{
  "name": "Monitor LG 24\"",
  "price": 1200,
  "category": "eletronicos",
  "stock": 5,
  "tags": ["monitor", "lg", "full-hd"],
  "attributes": {
    "resolucao": "1920x1080",
    "tamanho": "24 polegadas",
    "conexao": "HDMI"
  }
}
```

## Organização do projeto

```
src/
  config/       → configuração da conexão com o banco
  controllers/  → handlers de cada rota
  middlewares/  → autenticação JWT e tratamento de erros
  models/       → schemas Mongoose
  routes/       → mapeamento das rotas
  app.js        → configuração do Express
  server.js     → inicialização do servidor
```
