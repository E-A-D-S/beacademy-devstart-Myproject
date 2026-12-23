# Gestão de loja com Laravel 9

Projeto individual do curso: painel de uma loja com produtos, categorias e usuários, com áreas separadas para quem está logado e para o administrador.

![Listagem de produtos](docs/telas/produtos.webp)

## O que faz

- Login e cadastro de conta.
- Cadastro de produtos com código de barras, cor, tamanho, marca, preço de custo e de venda, categoria e foto.
- Cadastro de categorias.
- Gestão de usuários.
- Busca e paginação nas listagens.
- Rotas de criação, edição e exclusão restritas ao administrador.

| Novo produto | Categorias |
|---|---|
| ![Formulário de novo produto](docs/telas/novo-produto.webp) | ![Listagem de categorias](docs/telas/categorias.webp) |

![Listagem de usuários](docs/telas/usuarios.webp)

## O que pratiquei

Montar um CRUD completo a partir do que vi em aula, separar permissões por middleware, validar com Form Request e começar os testes com PHPUnit.

## Tecnologias

Laravel 9.20, PHP 8.0 ou 8.1 (versões aceitas pelo `composer.lock`), Laravel Breeze 1.11, Blade e Bootstrap 5.

## Como rodar

```bash
cd myproject
composer install
cp .env.example .env
php artisan key:generate
php artisan storage:link
php artisan serve
```

A pasta `database/` não foi versionada (está no `.gitignore`), então as tabelas são criadas à mão. Para usar SQLite, ajuste o `.env` com `DB_CONNECTION=sqlite` e `DB_DATABASE=/caminho/completo/database.sqlite` e execute neste arquivo o SQL abaixo:

<details>
<summary>SQL das tabelas (SQLite)</summary>

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, email TEXT NOT NULL UNIQUE,
  email_verified_at DATETIME, password TEXT NOT NULL, remember_token TEXT,
  is_admin INTEGER NOT NULL DEFAULT 0, image TEXT, created_at DATETIME, updated_at DATETIME);
CREATE TABLE posts (id INTEGER PRIMARY KEY AUTOINCREMENT, user_id INTEGER NOT NULL, title TEXT, post TEXT,
  active INTEGER NOT NULL DEFAULT 1, created_at DATETIME, updated_at DATETIME);
CREATE TABLE products (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, description TEXT, code_bars TEXT,
  color TEXT, size TEXT, brand TEXT, cost TEXT, sale TEXT, category TEXT, image TEXT, date TEXT,
  created_at DATETIME, updated_at DATETIME);
CREATE TABLE categories (id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT NOT NULL, created_at DATETIME, updated_at DATETIME);
```
</details>

Crie sua conta em `/register` e marque `is_admin = 1` no seu usuário para liberar os cadastros.

## Estrutura

```
myproject/                 o projeto individual (gestão da loja)
meu-app-laravel-atual/     a aplicação das aulas, usada como referência
```

## Sobre o projeto

Feito entre julho e agosto de 2022, no curso Devstart (Paylivre e BeAcademy). Projeto de estudo mantido como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
