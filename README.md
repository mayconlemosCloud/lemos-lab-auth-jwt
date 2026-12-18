<div align="center">

# 🔐 Lemos Lab · Auth JWT

**Autenticação completa em Node.js: access + refresh token, testes e CI em cada commit.**

[![CI](https://github.com/mayconlemosCloud/lemos-lab-auth-jwt/actions/workflows/ci.yml/badge.svg)](https://github.com/mayconlemosCloud/lemos-lab-auth-jwt/actions/workflows/ci.yml)
![Node.js](https://img.shields.io/badge/Node.js-18_LTS-339933?logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-blue)

</div>

## 🎬 Demonstração

![Demo](docs/demo-v2.webp)

## 📖 Sobre o Projeto

API em Node.js e TypeScript que demonstra uma arquitetura limpa e modular (inspirada em princípios de Clean Architecture/DDD) para lidar com fluxos de autenticação segura de usuários.

**Principais Funcionalidades:**
- 🛡️ **Segurança JWT:** Fluxo completo de Access e Refresh tokens.
- 🏗️ **Arquitetura Modular:** Separação clara de responsabilidades entre Controllers, Services e Repositórios.
- 📦 **Banco de Dados Zero-Config:** Utiliza SQLite (via `sqlite3`) para configuração instantânea, sem necessidade de Docker ou serviços externos.
- 🧪 **Test-Driven Development:** Suíte completa de testes integrados usando Jest e Supertest.
- 🤖 **CI Automatizado:** Pipeline de GitHub Actions configurado para Linting e Testes em cada commit.
- 🎨 **Interface Moderna:** Página de demonstração inclusa, construída com Vanilla HTML/CSS/JS (design Glassmorphism).

## 🚀 Início Rápido

**Requisitos:** Node.js 18 ou superior. Não é necessário banco de dados externo ou Docker.

```bash
# 1. Clone o repositório
git clone https://github.com/mayconlemosCloud/lemos-lab-auth-jwt.git
cd lemos-lab-auth-jwt

# 2. Instale as dependências
npm install

# 3. Configure o ambiente
# Copie o arquivo de exemplo (já contém padrões para desenvolvimento)
cp .env.example .env

# 4. Inicie o servidor
npm run dev
# → Página de Demonstração: http://localhost:3000
# → API REST: http://localhost:3000/api
```

## 🏗️ Arquitetura

O projeto segue uma estrutura baseada em módulos, onde cada funcionalidade (Auth, User) possui sua lógica encapsulada:

```
src/
├── config/          # Validação de env (Zod) e configurações de banco
├── modules/
│   ├── auth/        # Orquestração de login e geração de JWT
│   └── user/        # Armazenamento e gerenciamento de usuários
├── middlewares/     # Guard de autenticação JWT e Handler Global de Erros
├── shared/          # Entidades centrais e utilitários compartilhados (hash/crypt)
├── app.ts           # Configuração da aplicação Express
└── server.ts        # Ponto de entrada (bootstrap)
```

## 📡 Endpoints da API

| Método | Rota | Autenticação | Descrição |
|--------|-------|------|-------------|
| POST | `/api/user` | ❌ | Criar novo usuário (registro) |
| POST | `/api/auth/login` | ❌ | Autenticar e receber tokens |
| GET | `/api/user` | ✅ | Listar todos os usuários |
| GET | `/api/user/:id` | ✅ | Ver detalhes de um usuário único |
| PUT | `/api/user/:id` | ✅ | Atualizar perfil do usuário |
| DELETE | `/api/user/:id` | ✅ | Excluir usuário |

*As rotas protegidas exigem o Header `Authorization: Bearer <JWT_TOKEN>`*

## 🧪 Testes

```bash
npm test
# Executa testes integrados para todos os cenários de autenticação
```

## 🛠️ Tecnologias Utilizadas

| Camada | Tecnologia |
|-------|-----------|
| Runtime | Node.js 18 LTS |
| Linguagem | TypeScript 5 |
| Framework | Express.js |
| ORM | TypeORM |
| Banco de Dados | SQLite (sqlite3) |
| Autenticação | jsonwebtoken + bcryptjs |
| Validação | Zod |
| Testes | Jest + ts-jest + Supertest |
| CI/CD | GitHub Actions |

---

<div align="center"><sub>Feito por <a href="https://github.com/mayconlemosCloud">Maycon Lemos</a></sub></div>
