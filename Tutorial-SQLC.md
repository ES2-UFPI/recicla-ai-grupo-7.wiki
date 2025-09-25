#Tutorial SQLC

<img width="600" height="480" alt="image" src="https://github.com/user-attachments/assets/2880a616-1730-43bc-9c90-c3fd9cf65ba9" />

O SQLC é uma ferramenta que converte queries SQL em código tipado. Você escreve suas consultas em SQL, e o SQLC gera funções Python e classes de dados que podem ser usadas diretamente no projeto.

## Instalando GO

O SQLC é escrito em Go, por isso precisamos instalar o Go primeiro.

### Linux(Ubuntu/Mint)

Execute o seguinte comando para intalar:
```
sudo apt update
sudo apt install golang-go -y

``` 
### Windows
1.Vá até o site oficial do Go: [https://go.dev/dl/](https://go.dev/dl/)

2.Baixe o instalador `.msi` (Windows Installer).

3.Execute o instalador.

4.Abra o Prompt de Comando (cmd) ou PowerShell e verifique:
```
go version
```

## Instalando SQLC

### Linux 
```
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

### Windows 
```
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

No Windows, adicione `%USERPROFILE%\go\bin` ao `PATH` se necessário.

Verifique a instalação:
```
sqlc version
```
## Bibliotecas necessárias
Para que o SQLC funcione corretamente com Python, precisamos instalar algumas bibliotecas adicionais que serão usadas pelo código gerado. A principal é o SQLAlchemy, que serve como motor de conexão e execução de queries no banco de dados.

### Instalação
```
pip install sqlalchemy
```
### O que é o SQLAlchemy?
O SQLAlchemy é uma biblioteca Python que facilita a comunicação com bancos de dados.
Ele permite:
- Abrir conexões com diferentes bancos (SQLite, PostgreSQL, MySQL etc.).

- Executar queries SQL diretamente.

- Gerenciar transactions (commit e rollback).

- Integrar com ferramentas de geração de código, como o SQLC.

## Mini exemplo de conexão
```python
from sqlalchemy import create_engine

# Exemplo com SQLite (arquivo local)
engine = create_engine("sqlite:///example.db")

# Abre uma conexão
with engine.connect() as conn:
    result = conn.execute("SELECT sqlite_version();")
    version = result.fetchone()
    print("Versão do SQLite:", version[0])

```

Nesse exemplo simples:

- É criado um engine apontando para um banco SQLite (`example.db`).

- É aberto uma conexão (`with engine.connect() as conn`).

- É executado uma query (`SELECT sqlite_version();`).

- Por fim, o resultado é lido por  `fetchone()`.

Esse é exatamente o tipo de conexão que o código gerado pelo SQLC vai usar para executar as queries transformadas em funções Python.

## Estrutura de Diretórios 

Um projeto SQLC normalmente segue esta estrutura:

    my_app/
    │            
    ├── db/             
    │   ├── schema.sql  # Estrutura do banco
    │   └── query.sql   # Consultas SQL
    └── sqlc.yaml       # Configuração do SQLC


### Arquivo `sqlc.yaml`  
Este é o arquivo de configuração do SQLC, define como o código será gerado.

Ex:
```yaml
version: "2"
plugins:
  - name: "py"
    wasm:
      url: "https://downloads.sqlc.dev/plugin/sqlc-gen-python_1.0.0.wasm"
      sha256: "aca83e1f59f8ffdc604774c2f6f9eb321a2b23e07dc83fc12289d25305fa065b"
sql:
  - schema: "db/schema.sql"
    queries: "db/query.sql"
    engine: "postgresql"
    codegen:
      - plugin: "py"
        out: "db/gen_python"
        options:
          package: "mypackage"
          emit_sync_querier: true
          emit_async_querier: false
          # outros opcionais se quiser, como limite de parâmetros etc
```  
 
- `version: "2"` → versão da configuração do SQLC.

- `schema` → aponta para o arquivo com a definição do banco (schema.sql).

- `queries` → aponta para o arquivo com as queries (query.sql).

- `engine` → define o banco de dados (ex.: postgresql, mysql, sqlite).

- `gen` → define a linguagem e pasta de saída:

- `python` → o SQLC vai gerar código Python.

- `out: "db/gen"` → o código gerado será colocado na pasta db/gen/.

- `plugins` → plugins para o código em python

### Arquivo `schema.sql`
Este arquivo define a estrutura do banco de dados.
É nele que descrevemos tabelas, colunas, chaves primárias, estrangeiras etc.

```sql

CREATE TABLE IF NOT EXISTS users (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT NOT NULL
);


```
- `CREATE TABLE users` → cria a tabela users.

- `id SERIAL PRIMARY KEY` → cria a coluna id, que será numérica, auto-incrementada e chave primária.

- `name TEXT NOT NULL` → coluna obrigatória para armazenar o nome.

- `email TEXT UNIQUE NOT NULL` → coluna obrigatória que não pode se repetir (garante unicidade de e-mail).
 
Esse arquivo serve de base para o SQLC gerar as classes Python. (`models.py`)

### Arquivo `query.sql`

Este arquivo contém as queries SQL que serão transformadas em funções Python.

Exemplo:

```sql
-- name: GetUserByID :one
SELECT * FROM users WHERE id = $1;

-- name: ListUsers :many
SELECT * FROM users ORDER BY id;

-- name: CreateUser :one
INSERT INTO users (name, email)
VALUES ($1, $2)
RETURNING *;

```

SQL utiliza comentários especiais no código SQL para gerar as funções em python. Observe que em cada query, é adcionado um comentário informando o nome da função, retorno e argumentos.

- (`-- name:`) → cada query precisa de um nome e um tipo de retorno.

- `GetUserByID` → nome da função que será gerada.

- `:one` → indica que a query retorna um único registro.

- `:many` → indica que a query retorna vários registros.

- `:exec` → indica que a query só executa (sem retorno).

- `$1`, `$2` → parâmetros posicionais.

    `$1` será substituído pelo primeiro argumento da função Python.

    `$2` será substituído pelo segundo argumento, e assim por diante.

- `RETURNING *` → no caso do INSERT, retorna o registro recém-criado.

Esse arquivo serve de modelo para gerar as funções Python (`query.py`).


## Gerando o código

Agora que temos todos os arquivos (`schema.sql`, `query.sql`, `sqlc.yaml`), podemos rodar:

```
sqlc generate
```

O SQLC irá 
- Ler o schema.sql para entender a estrutura do banco.

- Ler o query.sql para transformar cada query em uma função Python.

- Criar a pasta db/gen/ com os arquivos gerados automaticamente.

Estrutura Resultante:

     db/gen/
     ├── models.py    # Representa tabelas do banco como classes Python
     └── queries.py   # Contém funções para executar cada query

Isso significa que o SQLC gerou código Python pronto para usar no projeto.

## Código Gerado

### Arquivo `models.py`

```python
import dataclasses


@dataclasses.dataclass()
class User:
    id: int
    name: str
    email: str

```
- Cada tabela do banco vira uma dataclass.

- Os campos são tipados de acordo com o schema.sql.

- No Python, você pode instanciar `User` como se fosse uma entidade normal:

```python
u = User(id=1, name="Maria", email="maria@example.com")

```
### Arquivo `query.py`
O SQLC vai gerar, a partir dos modelos mostrados anteriormente, o seguinte arquivo:

```python
# Code generated by sqlc. DO NOT EDIT.
# versions:
#   sqlc v1.30.0
# source: query.sql
from typing import Iterator, Optional

import sqlalchemy

from mypackage import models


CREATE_USER = """-- name: create_user \\:one
INSERT INTO users (name, email)
VALUES (:p1, :p2)
RETURNING id, name, email
"""


GET_USER_BY_ID = """-- name: get_user_by_id \\:one
SELECT id, name, email FROM users WHERE id = :p1
"""


LIST_USERS = """-- name: list_users \\:many
SELECT id, name, email FROM users ORDER BY id
"""


class Querier:
    def __init__(self, conn: sqlalchemy.engine.Connection):
        self._conn = conn

    def create_user(self, *, name: str, email: str) -> Optional[models.User]:
        row = self._conn.execute(sqlalchemy.text(CREATE_USER), {"p1": name, "p2": email}).first()
        if row is None:
            return None
        return models.User(
            id=row[0],
            name=row[1],
            email=row[2],
        )

    def get_user_by_id(self, *, id: int) -> Optional[models.User]:
        row = self._conn.execute(sqlalchemy.text(GET_USER_BY_ID), {"p1": id}).first()
        if row is None:
            return None
        return models.User(
            id=row[0],
            name=row[1],
            email=row[2],
        )

    def list_users(self) -> Iterator[models.User]:
        result = self._conn.execute(sqlalchemy.text(LIST_USERS))
        for row in result:
            yield models.User(
                id=row[0],
                name=row[1],
                email=row[2],
            )
```

`class Querier`:
Essa classe é um cliente de acesso ao banco. Cada função dentro dela corresponde a uma query definida em query.sql.

- `create_user`: insere um novo usuário no banco e retorna um objeto models.User.

- `get_user_by_id`: busca um único usuário pelo id.

- `list_users`: retorna todos os usuários como um iterador de objetos models.User.

Em resumo: você escreve SQL puro → o SQLC transforma isso em funções Python tipadas, prontas para serem usadas no repositório da API.


## Exemplo prático com SQLite
Agora um código para testas as funções geradas pelo SQLC com SQLite (mais simples que Postgres, apenas para exemplificação).

```python
import sqlalchemy
from db.gen_python.query import Querier

def main():
    # Criar engine para SQLite (arquivo local chamado example.db)
    engine = sqlalchemy.create_engine("sqlite:///example.db")

    # Usando begin(), a transação é commitada automaticamente
    with engine.begin() as conn:
        # Criar tabela se não existir
        conn.execute(sqlalchemy.text("""
        CREATE TABLE IF NOT EXISTS users (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT NOT NULL
        )
        """))

        # Instanciar o cliente SQLC
        querier = Querier(conn)

        # Criar alguns usuários
        u1 = querier.create_user(name="Alice", email="alice@example.com")
        u2 = querier.create_user(name="Bob", email="bob@example.com")

        print("✅ Usuários criados:")
        print(u1)
        print(u2)

        # Buscar um usuário por ID
        user = querier.get_user_by_id(id=1)
        print("\n🔍 Usuário com ID=1:")
        print(user)

        # Listar todos os usuários
        print("\n📋 Todos os usuários:")
        for u in querier.list_users():
            print(u)

    # Aqui a conexão foi automaticamente fechada e commitada
    print("\n🔒 Conexão fechada e dados salvos no banco.")

if __name__ == "__main__":
    main()

```

Esse teste cria um banco SQLite para testes usando SQLAlchemy, passa a conexão para o Querier criado com o SQLC e, utilizando as funções criadas usando SQLC, insere e retorna exemplos de usuários testes.

## Conclusão

O SQLC traz uma abordagem poderosa para unir o melhor dos dois mundos: a flexibilidade do SQL puro com a segurança e organização de código fortemente tipado.

Ao gerar automaticamente funções a partir de queries SQL declaradas, ele elimina boa parte do boilerplate que normalmente precisaríamos escrever para interagir com o banco de dados. Isso significa menos erros de digitação em strings SQL, menos risco de inconsistências e maior produtividade no desenvolvimento.

✅ Principais vantagens práticas:

- Segurança de tipos: as queries são analisadas em tempo de compilação, garantindo que parâmetros, colunas e retornos sejam compatíveis com os modelos definidos.

- Eliminação de SQL dinâmico em strings espalhadas: toda a lógica de banco fica centralizada em arquivos `.sql`, gerando funções de acesso claras e reutilizáveis.

- Integração limpa com o ORM ou conexão direta: no caso do Python, o SQLC gera métodos prontos para uso com `sqlalchemy`, o que facilita tanto projetos pequenos (SQLite local) quanto grandes (PostgreSQL em produção).

- Manutenção facilitada: ao alterar uma query no arquivo `.sql`, o SQLC regenera as funções, evitando que inconsistências se espalhem pelo código.

- Desempenho previsível: como o SQL é escrito pelo desenvolvedor e não gerado por ORM de forma automática, é possível otimizar cada consulta conforme a necessidade do sistema.

Em resumo, o SQLC fornece produtividade, segurança e clareza, permitindo que times de desenvolvimento mantenham um controle direto sobre as queries sem abrir mão de boas práticas de engenharia de software.


## Vídeo Tutorial

[link do vídeo tutorial](https://www.youtube.com/watch?v=Jhmf4-Y3VNI)