# Projeto Full Stack (Laravel + React)

> Projeto desenvolvido para estudo e prática de uma aplicação full stack com Laravel no backend e React no frontend.

---

## 🛠 Tecnologias Utilizadas

### 🔙 Backend
- Laravel
- Eloquent ORM
- API REST
- SQLite

### 🔜 Frontend
- React
- Axios
- Vite

---

## ✨ Funcionalidades

- ✅ Listagem de usuários
- ✅ Criação de usuários
- ✅ Edição de usuários
- ✅ Exclusão de usuários
- ✅ Interface em modo escuro (Dark Mode)

---

## 🧠 Objetivo do Projeto

Este projeto foi desenvolvido com foco em:

- Entender a estrutura MVC do Laravel
- Trabalhar com Eloquent ORM
- Criar e consumir uma API REST
- Integrar frontend React com backend Laravel
- Praticar desenvolvimento Full Stack

---

## ⚙️ Como Executar o Projeto

### 📌 Pré-requisitos

- PHP 8+
- Composer
- Node.js 18+
- NPM

---


### 🔙 Backend (Laravel)

```bash
# Acesse a pasta do backend
cd backend

# Instale as dependências do PHP
composer install

# Copie o arquivo de ambiente
cp .env.example .env

# Gere a chave da aplicação
php artisan key:generate

# Execute as migrações para criar as tabelas
php artisan migrate

# Inicie o servidor de desenvolvimento
php artisan serve


🔜 Frontend (React) 

# Acesse a pasta do frontend
cd frontend

# Instale as dependências do Node
npm install

# Inicie o servidor de desenvolvimento
npm run dev
