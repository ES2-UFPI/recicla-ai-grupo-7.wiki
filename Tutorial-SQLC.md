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
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL
);


```
- `CREATE TABLE users` → cria a tabela users.

- `id INTEGER PRIMARY KEY` → cria a coluna id, que será numérica, auto-incrementada e chave primária.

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

Esse arquivo serve de modelo para gerar as funções Python (`queries.py`).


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
### Arquivo `queries.py`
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

