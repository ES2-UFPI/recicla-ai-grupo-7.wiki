#Tutorial SQLC

<img width="600" height="480" alt="image" src="https://github.com/user-attachments/assets/2880a616-1730-43bc-9c90-c3fd9cf65ba9" />

O SQLC é uma ferramenta que converte queries SQL em código tipado. Você escreve suas consultas em SQL, e o SQLC gera funções Python e classes de dados que podem ser usadas diretamente no projeto.

## Instalando GO

O SQLC é escrito em Go, por isso precisamos instalar o Go primeiro.

### - Linux(Ubuntu/Mint)

Execute o seguinte comando para intalar:
```
sudo apt update
sudo apt install golang-go -y

``` 
### - Windows
1.Vá até o site oficial do Go: [https://go.dev/dl/](https://go.dev/dl/)

2.Baixe o instalador `.msi` (Windows Installer).

3.Execute o instalador.

4.Abra o Prompt de Comando (cmd) ou PowerShell e verifique:
```
go version
```

## Instalando SQLC

### - Linux 
```
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

### - Windows 
```
go install github.com/sqlc-dev/sqlc/cmd/sqlc@latest
```

No Windows, adicione %USERPROFILE%\go\bin ao PATH se necessário.

Verifique a instalação:
```
sqlc version
```

## Estrutura de Diretórios 

Um projeto SQLC normalmente segue esta estrutura:

myapp/
├── db/
│   ├── schema.sql     # Estrutura do banco
│   └── query.sql      # Consultas SQL
└── sqlc.yaml          # Configuração do SQLC


