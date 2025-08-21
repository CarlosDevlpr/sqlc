# 🚀 Aprendendo SQLC - Type-Safe SQL para Go

Este repositório contém um projeto prático para aprender **SQLC**, uma ferramenta incrível que gera código Go type-safe a partir de SQL.

## 🤔 O que é SQLC?

**SQLC** é uma ferramenta que:
- ✅ Gera código Go automaticamente a partir de SQL
- ✅ Garante **type safety** em tempo de compilação
- ✅ Oferece performance máxima (SQL puro, sem ORM)
- ✅ Mantém a familiaridade do SQL tradicional

### Como funciona:

```sql
-- Você escreve SQL normal:
-- name: GetUser :one
SELECT * FROM users WHERE id = $1;
```

```go
// SQLC gera automaticamente:
func (q *Queries) GetUser(ctx context.Context, id uuid.UUID) (User, error) {
    // código gerado automaticamente
}
```

## 📁 Estrutura do Projeto

```
projeto/
├── sql/
│   ├── schema.sql        # Schema das tabelas
│   └── queries/          # Queries SQL
│       ├── user.sql      # Queries de usuários
│       └── post.sql      # Queries de posts
├── internal/
│   └── db/              # Código Go gerado pelo SQLC
├── sqlc.yaml           # Configuração do SQLC
├── docker-compose.yml  # PostgreSQL para desenvolvimento
└── go.mod             # Dependências Go
```

## ⚙️ Configuração

### 1. Instalar SQLC

```bash
# Via Go
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest

# Via Snap (Ubuntu)
sudo snap install sqlc

# Verificar instalação
sqlc version
```

### 2. Configuração do SQLC (`sqlc.yaml`)

```yaml
version: "2"
sql:
  - engine: "postgresql"
    queries: "./sql/queries/"
    schema: "./sql/schema.sql"
    gen:
      go:
        package: "db"
        out: "./internal/db"
        emit_json_tags: true
```

### 3. Configurar Banco de Dados

```bash
# Subir PostgreSQL
docker-compose up -d

# Aplicar schema
docker exec -i meu_postgres psql -U postgres -d meuapp < sql/schema.sql
```

## 🗄️ Schema do Banco

O projeto usa um schema simples com duas tabelas relacionadas:

```sql
-- Tabela de usuários
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);

-- Tabela de posts
CREATE TABLE posts (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    user_id UUID NOT NULL REFERENCES users(id)
);
```

## 📝 Queries SQL

### Usuários (`sql/queries/user.sql`)

```sql
-- name: CreateUser :one
INSERT INTO users (name, email)
VALUES($1, $2)
RETURNING *;

-- name: GetUser :one
SELECT * FROM users WHERE id = $1;

-- name: ListUsers :many
SELECT * FROM users ORDER BY created_at DESC;

-- name: DeleteUser :exec
DELETE FROM users WHERE id = $1;
```

### Posts (`sql/queries/post.sql`)

```sql
-- name: CreatePost :one
INSERT INTO posts (title, content, user_id)
VALUES($1, $2, $3)
RETURNING *;

-- name: GetPost :one
SELECT * FROM posts WHERE id = $1;

-- name: ListPosts :many
SELECT * FROM posts ORDER BY created_at DESC;

-- name: ListPostsByUser :many
SELECT * FROM posts 
WHERE user_id = $1 
ORDER BY created_at DESC;

-- name: UpdatePost :one
UPDATE posts 
SET title = $2, content = $3
WHERE id = $1
RETURNING *;

-- name: DeletePost :exec
DELETE FROM posts WHERE id = $1;
```

## 🎯 Tipos de Query SQLC

| Tipo | Descrição | Uso |
|------|-----------|-----|
| `:one` | Retorna 1 registro | SELECT com WHERE único, INSERT/UPDATE com RETURNING |
| `:many` | Retorna vários registros | SELECT que pode retornar múltiplas linhas |
| `:exec` | Executa sem retorno | DELETE, INSERT/UPDATE sem RETURNING |

## 🔧 Comandos Úteis

```bash
# Gerar código Go
sqlc generate

# Verificar queries (lint)
sqlc vet

# Compilar queries (verifica sintaxe)
sqlc compile

# Ver versão
sqlc version
```

## 💻 Código Gerado

Após `sqlc generate`, o SQLC cria automaticamente:

### `internal/db/models.go`
```go
type User struct {
    ID        uuid.UUID `json:"id"`
    CreatedAt time.Time `json:"created_at"`
    UpdatedAt time.Time `json:"updated_at"`
    Name      string    `json:"name"`
    Email     string    `json:"email"`
}

type Post struct {
    ID        uuid.UUID `json:"id"`
    CreatedAt time.Time `json:"created_at"`
    UpdatedAt time.Time `json:"updated_at"`
    Title     string    `json:"title"`
    Content   string    `json:"content"`
    UserID    uuid.UUID `json:"user_id"`
}
```

### `internal/db/user.sql.go`
```go
func (q *Queries) CreateUser(ctx context.Context, arg CreateUserParams) (User, error)
func (q *Queries) GetUser(ctx context.Context, id uuid.UUID) (User, error)
func (q *Queries) ListUsers(ctx context.Context) ([]User, error)
func (q *Queries) DeleteUser(ctx context.Context, id uuid.UUID) error
```

## 🚀 Como Usar no Código

```go
package main

import (
    "context"
    "database/sql"
    "fmt"
    "log"

    "seu-projeto/internal/db"
    _ "github.com/lib/pq"
)

func main() {
    // Conectar ao banco
    database, err := sql.Open("postgres", "postgres://postgres:minhasenha@localhost:5432/meuapp?sslmode=disable")
    if err != nil {
        log.Fatal(err)
    }
    defer database.Close()

    // Criar instância do SQLC
    queries := db.New(database)

    // Usar as funções geradas
    ctx := context.Background()

    // Criar usuário
    user, err := queries.CreateUser(ctx, db.CreateUserParams{
        Name:  "João Silva",
        Email: "joao@email.com",
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Usuário criado: %+v\n", user)

    // Buscar usuário
    foundUser, err := queries.GetUser(ctx, user.ID)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Usuário encontrado: %+v\n", foundUser)

    // Criar post
    post, err := queries.CreatePost(ctx, db.CreatePostParams{
        Title:   "Meu primeiro post",
        Content: "Conteúdo do post...",
        UserID:  user.ID,
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Post criado: %+v\n", post)

    // Listar posts do usuário
    userPosts, err := queries.ListPostsByUser(ctx, user.ID)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Posts do usuário: %+v\n", userPosts)
}
```

## ✅ Vantagens do SQLC

### ✅ **Type Safety**
```go
// ❌ Com SQL puro - propenso a erros
rows.Scan(&user.ID, &user.Name) // E se mudar a ordem das colunas?

// ✅ Com SQLC - type safe
user, err := queries.GetUser(ctx, userID) // Compilador garante os tipos
```

### ✅ **Performance**
- SQL puro, sem overhead de ORM
- Queries preparadas automaticamente
- Zero reflexão em runtime

### ✅ **Manutenibilidade**
- SQL familiar e explícito
- Erros detectados em compile time
- Refatoração segura com IDE

### ✅ **Produtividade**
- Autocomplete funciona perfeitamente
- Sem mapear structs manualmente
- Documentação automática

## 🔄 Workflow de Desenvolvimento

1. **Escrever SQL** em `sql/queries/`
2. **Executar** `sqlc generate`
3. **Usar funções geradas** no código Go
4. **Repetir** conforme necessário

## 📚 Recursos Adicionais

- [Documentação Oficial SQLC](https://docs.sqlc.dev/)
- [Playground Online](https://play.sqlc.dev/)
- [Exemplos no GitHub](https://github.com/sqlc-dev/sqlc/tree/main/examples)

## 🎯 Próximos Passos

- [ ] Implementar transações
- [ ] Adicionar validações
- [ ] Criar testes unitários
- [ ] Implementar migration system
- [ ] Adicionar logging
- [ ] Construir API REST
---

## 📝 Notas

Este projeto é focado no **aprendizado do SQLC**. O objetivo é entender como gerar código type-safe e trabalhar com SQL de forma eficiente em Go.

**SQLC != ORM**. É uma ferramenta de geração de código que mantém você próximo ao SQL, oferecendo type safety sem sacrificar performance.