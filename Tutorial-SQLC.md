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

    meu_app/
    │
    ├── android/         # Código específico para Android (Java/Kotlin, Gradle)
    ├── build/           # Arquivos gerados automaticamente durante a compilação
    ├── ios/             # Código específico para iOS (Swift/Objective-C, Xcode)
    ├── lib/             # Código Dart principal do app
    │   ├── main.dart    # Ponto de entrada do aplicativo
    │   └── ...          # Outros arquivos/folders organizados pelo dev
    ├── test/            # Testes unitários e de widget
    ├── web/             # Suporte para aplicações Flutter Web
    ├── windows/         # Código específico para Windows (se habilitado)
    ├── linux/           # Código específico para Linux (se habilitado)
    ├── macos/           # Código específico para macOS (se habilitado)
    ├── pubspec.yaml     # Configurações do projeto e dependências
    ├── pubspec.lock     # Versões exatas das dependências
    └── README.md        # Informações sobre o projeto


