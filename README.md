# 🍭 Lolli Pet - Sistema de Agendamento Veterinário

Um sistema completo para gerenciamento de clínica veterinária e petshop, com funcionalidades de agendamento, gerenciamento de clientes, registro de pets e prontuários eletrônicos.

---

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Configuração](#instalação-e-configuração)
- [Como Rodar o Projeto](#como-rodar-o-projeto)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [API Endpoints](#api-endpoints)
- [Funcionalidades](#funcionalidades)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Visão Geral

**Lolli Pet** é uma aplicação full-stack desenvolvida para facilitar o gerenciamento de clínicas veterinárias e petshops. O sistema oferece:

- ✅ Autenticação e autorização com JWT
- ✅ Agendamento de consultas e serviços
- ✅ Gerenciamento de clientes e pets
- ✅ Prontuários eletrônicos com arquivo
- ✅ Upload de fotos e documentos
- ✅ Interface responsiva com tema claro/escuro
- ✅ API REST bem documentada

---

## 🛠️ Tecnologias

### Backend
- **Node.js** (v22)
- **Express.js** - Framework web
- **Sequelize** - ORM para banco de dados
- **MariaDB** - Banco de dados relacional
- **JWT** - Autenticação
- **bcryptjs** - Hash de senhas
- **Multer** - Upload de arquivos
- **CORS** - Cross-origin requests
- **Dotenv** - Variáveis de ambiente

### Frontend
- **React** (v19)
- **TypeScript** - Tipagem estática
- **Vite** - Build tool
- **React Router** - Roteamento
- **React Hook Form** - Gerenciamento de formulários
- **Tailwind CSS** - Styling
- **Zod** - Validação de schemas
- **Lucide React** - Ícones
- **UUID** - Geração de IDs

### DevOps
- **Docker** - Containerização
- **Docker Compose** - Orquestração de containers
- **Nodemon** - Auto-reload em desenvolvimento

---

## 📦 Pré-requisitos

Escolha uma das opções:

### 1: Usando Docker
- Docker >= 20.10
- Docker Compose >= 1.29

---

## 🚀 Instalação e Configuração

### 1: Com Docker

#### 1. Clone o repositório
```bash
git clone https://github.com/devluansantana/lollipet-site.git
cd lollipet-site
```

#### 2. Configure as variáveis de ambiente
Edite o arquivo `.env.example` na pasta `backend-lolli-pet/` para `.env`

#### 3. Inicie os containers
```bash
docker-compose up --build
```

Aguarde até ver as mensagens:
- Backend: `Escutando na porta: 3001`
- Frontend: `VITE v7.x.x ready in XXX ms`

### URLs de Acesso
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:3001
- **Health Check**: http://localhost:3001/

---

## 📁 Estrutura do Projeto

```
site-lollipet/
├── backend-lolli-pet/              # Backend Node.js + Express
│   ├── src/
│   │   ├── config/                 # Configurações (DB, multer)
│   │   ├── controllers/            # Lógica de negócio
│   │   ├── models/                 # Modelos Sequelize
│   │   ├── routes/                 # Definição de rotas
│   │   ├── middlewares/            # Middlewares (auth, etc)
│   │   └── database/               # Migrations
│   ├── uploads/                    # Diretório de uploads
│   ├── docs/
│   │   └── API_ROUTES.md           # Documentação da API
│   ├── app.js                      # Configuração Express
│   ├── server.js                   # Servidor principal
│   └── package.json
│
├── lolli-pet-web/                  # Frontend React + TypeScript
│   ├── src/
│   │   ├── components/
│   │   │   ├── pages/              # Páginas da aplicação
│   │   │   ├── context/            # Context API (auth, theme)
│   │   │   └── *.tsx               # Componentes globais
│   │   ├── services/               # API client (Axios)
│   │   ├── schemas/                # Zod schemas
│   │   ├── styles/                 # CSS global
│   │   ├── App.tsx                 # Rotas principais
│   │   └── main.tsx                # Entry point
│   ├── public/                     # Arquivos estáticos
│   └── package.json
│
├── docker-compose.yml              # Orquestração de containers
└── README.md                        # Este arquivo
```

---

## 🔌 API Endpoints

### Autenticação
```
POST   /token/                    Login (gera JWT token)
```

### Veterinários
```
POST   /veterinarios/             Criar novo veterinário
GET    /veterinarios/             Listar todos os veterinários
GET    /veterinarios/me           Obter dados do veterinário autenticado
PUT    /veterinarios/             Atualizar veterinário autenticado
DELETE /veterinarios/             Deletar veterinário autenticado
```

### Clientes
```
POST   /clientes                  Criar novo cliente
GET    /clientes                  Listar todos os clientes
GET    /clientes/:id              Obter cliente específico
PUT    /clientes/                 Atualizar cliente
DELETE /clientes/                 Deletar cliente
```

### Pets
```
POST   /pets                      Criar novo pet
GET    /pets                      Listar todos os pets
GET    /pets/:id                  Obter pet específico
PUT    /pets/                     Atualizar pet
DELETE /pets/                     Deletar pet
```

### Agendamentos
```
POST   /agendamentos              Criar novo agendamento
GET    /agendamentos              Listar agendamentos
GET    /agendamentos/:id          Obter agendamento específico
PUT    /agendamentos/             Atualizar agendamento
DELETE /agendamentos/             Deletar agendamento
```

### Prontuários
```
POST   /prontuarios               Criar novo prontuário
GET    /prontuarios               Listar prontuários
GET    /prontuarios/:id           Obter prontuário específico
PUT    /prontuarios/              Atualizar prontuário
DELETE /prontuarios/              Deletar prontuário
```

### Uploads
```
POST   /fotos/                    Upload de fotos
POST   /prontuario-arquivos/      Upload de arquivos de prontuário
```

**Nota:** Endpoints protegidos requerem header:
```
Authorization: Bearer <seu_jwt_token>
```

---

## ✨ Funcionalidades

### 🔐 Autenticação
- Registro de veterinários
- Login com geração de JWT token
- Senhas criptografadas com bcryptjs
- Middleware de proteção de rotas

### 👥 Gerenciamento de Clientes
- Criar, editar e deletar clientes
- Visualizar informações de contato
- Associar múltiplos pets a cada cliente
- Upload de fotos

### 🐾 Gerenciamento de Pets
- Registrar pets (nome, espécie, raça, etc)
- Vincular pets a clientes
- Histórico de saúde

### 📅 Agendamentos
- Agendar consultas clínicas
- Agendar serviços de petshop
- Visualizar agenda completa
- Confirmação e cancelamento

### 📋 Prontuários Eletrônicos
- Criar e manter prontuários de cada pet
- Registrar histórico médico
- Upload de documentos e exames
- Acesso fácil ao histórico

### 🌓 Interface
- Design responsivo com Tailwind CSS
- Tema claro/escuro
- Navegação intuitiva
- Ícones com Lucide React

---

## 🔧 Variáveis de Ambiente

### Backend (.env)

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `APP_PORT` | Porta do servidor | `3001` |
| `DATABASE_HOST` | Host do banco de dados | `localhost` ou `db` (Docker) |
| `DATABASE_PORT` | Porta do MariaDB | `3306` |
| `DATABASE_USERNAME` | Usuário do banco | `root` |
| `DATABASE_PASSWORD` | Senha do banco | `4j7fzytr` |
| `DATABASE` | Nome do banco | `lolliPet` |
| `JWT_SECRET` | Chave secreta para JWT | `sua_chave_super_secreta` |

### Frontend

O frontend se conecta automaticamente à API em `http://localhost:3001` em desenvolvimento. Para produção, configure a URL base no arquivo `src/services/api.ts`.

---

## 🐛 Troubleshooting

### Docker
**Problema:** Container do banco não inicializa
```bash
# Solução: Verifique os logs
docker-compose logs db

# Limpe os volumes e tente novamente
docker-compose down -v
docker-compose up --build
```

**Problema:** Erro de conexão com banco
```bash
# Verifique se o container está saudável
docker-compose ps

# Aguarde a inicialização (pode levar até 30 segundos)
```

### Local
**Problema:** Erro "Cannot find module"
```bash
# Limpe e reinstale dependências
rm -rf node_modules package-lock.json
npm install
```

**Problema:** Porta 3001 já em uso
```bash
# Encontre o processo usando a porta
lsof -i :3001  # macOS/Linux
netstat -ano | findstr :3001  # Windows

# Mude a porta no .env
APP_PORT=3002
```

**Problema:** Migrations não executam
```bash
# Verifique a conexão com o banco
npm run migrate -- --verbose

# Verifique as credenciais no .env
```

---

## 📚 Documentação Adicional

- [API Routes Detalhado](./backend-lolli-pet/docs/API_ROUTES.md) - Documentação completa de cada endpoint
- [Models](./backend-lolli-pet/src/models/) - Estrutura dos dados
- [Controllers](./backend-lolli-pet/src/controllers/) - Lógica de negócio
- [Routes](./backend-lolli-pet/src/routes/) - Definição de endpoints

---

## 👨‍💻 Desenvolvimento

### Scripts Disponíveis

**Backend**
```bash
npm run dev      # Inicia com nodemon (auto-reload)
npm start        # Inicia modo produção
npm run migrate  # Executa migrations
npm run lint     # Verifica código com ESLint
```

**Frontend**
```bash
npm run dev      # Inicia Vite em desenvolvimento
npm run build    # Build para produção
npm run preview  # Preview da build
npm run lint     # Verifica código com ESLint
```

### Convenções de Código
- Backend: JavaScript (ES6+)
- Frontend: TypeScript + React
- Estilo: ESLint
- CSS: Tailwind CSS

---

## 🤝 Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

---

## 📄 Licença

Este projeto está sob a licença ISC.

---

## 🎓 Projeto Acadêmico

Lolli Pet é um projeto desenvolvido para o curso de **Análise e Desenvolvimento de Sistemas** da **Estácio**.

**Disciplina:** Desenvolvimento Web Java  
**Período:** 2025.2  

---