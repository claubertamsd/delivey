# 📦 Delivery API

Uma API REST para gerenciamento de entregas de encomendas, desenvolvida com Node.js, TypeScript, Express e Prisma.

## 🚀 Tecnologias

- **Node.js** - Ambiente de execução JavaScript
- **TypeScript** - Superset do JavaScript com tipagem estática
- **Express** - Framework web para Node.js
- **Prisma** - ORM para TypeScript e Node.js
- **PostgreSQL** - Banco de dados relacional
- **JWT** - Autenticação via JSON Web Tokens
- **Bcrypt** - Hash de senhas
- **Zod** - Validação de schemas
- **Jest** - Framework de testes
- **Docker** - Containerização do banco de dados

## 📋 Funcionalidades

### 👥 Usuários
- ✅ Criação de usuários (clientes e vendedores)
- ✅ Autenticação com JWT
- ✅ Diferentes níveis de acesso (customer/sale)

### 📦 Entregas
- ✅ Criação de entregas
- ✅ Listagem de entregas
- ✅ Atualização de status das entregas
- ✅ Controle de autorização por usuário

### 📋 Logs de Entrega
- ✅ Registro de histórico das entregas
- ✅ Rastreamento de mudanças de status
- ✅ Consulta de logs por entrega

### 🔐 Status de Entrega
- `processing` - Em processamento
- `shipped` - Enviado
- `delivered` - Entregue

## 🔧 Instalação e Configuração

### Pré-requisitos
- Node.js (v18 ou superior)
- Docker e Docker Compose
- npm ou yarn


### 2. Instale as dependências
```bash
npm install
```

### 3. Configure as variáveis de ambiente
Crie um arquivo `.env` na raiz do projeto:
```env
# Database
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/seubanco"

# JWT
JWT_SECRET="seu_jwt_secret_aqui"
```

### 4. Inicie o banco de dados
```bash
docker-compose up -d
```

### 5. Execute as migrações do banco
```bash
npx prisma migrate dev
```

### 6. Inicie a aplicação
```bash
npm run dev
```

A API estará disponível em `http://localhost:3333`

## 📝 Scripts Disponíveis

```bash
# Desenvolvimento com watch mode
npm run dev

# Executar testes em modo watch
npm run test:dev

# Gerar cliente do Prisma
npx prisma generate

# Executar migrações
npx prisma migrate dev

# Visualizar banco de dados
npx prisma studio
```

## 🛣️ Rotas da API

### 🔐 Autenticação
```
POST /sessions - Login de usuário
```

### 👥 Usuários
```
POST /users - Criar novo usuário
```

### 📦 Entregas
```
GET    /deliveries - Listar entregas do usuário
POST   /deliveries - Criar nova entrega
PUT    /deliveries/:id/status - Atualizar status da entrega
```

### 📋 Logs de Entrega
```
GET  /delivery-logs/:deliveryId - Buscar logs de uma entrega
POST /delivery-logs - Criar novo log de entrega
```

## 🔒 Autenticação

A API utiliza JWT (JSON Web Tokens) para autenticação. Inclua o token no header das requisições:

```
Authorization: Bearer <seu_jwt_token>
```

### Tipos de Usuário
- **customer** - Cliente (pode criar e visualizar suas próprias entregas)
- **sale** - Vendedor (pode gerenciar entregas e atualizar status)

## 📋 Exemplo de Uso

### 1. Criar um usuário
```bash
POST /users
Content-Type: application/json

{
  "name": "João Silva",
  "email": "joao@example.com",
  "password": "123456",
  "role": "customer"
}
```

### 2. Fazer login
```bash
POST /sessions
Content-Type: application/json

{
  "email": "joao@example.com",
  "password": "123456"
}
```

### 3. Criar uma entrega
```bash
POST /deliveries
Authorization: Bearer <token>
Content-Type: application/json

{
  "description": "Entrega de smartphone"
}
```

### 4. Atualizar status da entrega
```bash
PUT /deliveries/:id/status
Authorization: Bearer <token>
Content-Type: application/json

{
  "status": "shipped"
}
```

## 🧪 Testes

Execute os testes com:
```bash
npm run test:dev
```

Os testes incluem:
- Testes unitários dos controllers
- Testes de integração das rotas
- Validação de autenticação e autorização



## 👨‍💻 Autor

**Claubert Santos**

## 📄 Licença

Este projeto está sob a licença ISC.

---

⚡ **Dica**: Use o Prisma Studio (`npx prisma studio`) para visualizar e gerenciar os dados do banco de forma visual!
