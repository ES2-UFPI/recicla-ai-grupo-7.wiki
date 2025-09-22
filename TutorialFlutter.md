# Tutorial de Flutter

![Flutter Logo](./assets/flutter.png)

O Flutter é um framework de código aberto da linguagem Dart, desenvolvido pelo Google, que permite a criação de aplicações nativas para dispositivos móveis, web e desktop a partir de uma única base de código.

Ela foi a escolha para o desenvolvimento do frontend do aplicativo devido à sua capacidade de criar interfaces de usuário altamente responsivas e atraentes, além de oferecer um desempenho próximo ao nativo.

## A linguagem Dart

Dart é uma linguagem de programação orientada a objetos, com sintaxe que se assemelha a uma mistura de Java e JavaScript.

Além disso ela possui um sistema de hot reload, que permite aos desenvolvedores verem as mudanças no código em tempo real, sem a necessidade de recompilar a aplicação.

Segue um exemplo simples de código Dart que imprime "Olá, Mundo!" no console:

```dart
void main() {
  print('Olá, Mundo!');
}
```

## Estrutura de Pastas no Flutter

Ao criar um novo projeto Flutter, a estrutura de diretórios é organizada
da seguinte forma:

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

### Pastas Principais

#### `lib/`

-   Onde fica o código Dart do app.
-   Recomenda-se organizar em subpastas, como:
    -   `screens/` → Telas da aplicação.
    -   `widgets/` → Componentes reutilizáveis.
    -   `models/` → Modelos de dados.
    -   `services/` → Serviços (APIs, banco de dados).
    -   `utils/` → Funções auxiliares.

#### `test/`

-   Onde ficam os testes de unidade e de interface.

#### `android/` e `ios/`

-   Contêm código nativo específico de cada plataforma.
-   Pode haver outros tipos de pastas, como `web/`, `windows/`, `linux/`, `macos/`, porêm são menos importantes para o desenvolvimento do nosso projeto.
#### `pubspec.yaml`

-   Arquivo central de configuração.
-   Lista dependências, assets (imagens, fontes) e informações do app.

------------------------------------------------------------------------

### Exemplo de Organização do `lib/`

    lib/
    ├── main.dart
    ├── screens/
    │   ├── home_screen.dart
    │   └── login_screen.dart
    ├── widgets/
    │   ├── custom_button.dart
    │   └── input_field.dart
    ├── models/
    │   └── user.dart
    ├── services/
    │   └── api_service.dart
    └── utils/
        └── constants.dart

Essa estrutura ajuda a manter o projeto **limpo, modular e escalável**.


## Principais Conceitos do Flutter

1. **Widgets** - A base de qualquer aplicação Flutter. Tudo em Flutter é um widget, desde elementos visuais como botões e textos até layouts complexos.
2. **State Management** - Refere-se à forma como o estado da aplicação é gerenciado. Existem várias abordagens, como Provider, Riverpod, Bloc, entre outras.
3. **Navigation** - Flutter oferece um sistema de navegação robusto para gerenciar a transição entre diferentes telas e rotas na aplicação.
4. **Asynchronous Programming** - Dart suporta programação assíncrona com `async` e `await`, facilitando operações como chamadas de rede e manipulação de arquivos sem bloquear a interface do usuário.
5. **Stateful vs Stateless Widgets** - Widgets podem ser classificados como Stateful (com estado) ou Stateless (sem estado). Stateful widgets podem manter e atualizar seu estado interno, enquanto Stateless widgets são imutáveis após serem construídos.
6. **Hierarquia de Widgets** - A construção da interface do usuário em Flutter é feita através da composição de widgets em uma hierarquia, onde widgets podem conter outros widgets como filhos.

Segue um exemplo simples de um widget Stateful que exibe um contador:

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: CounterScreen(),
    );
  }
}

class CounterScreen extends StatefulWidget {
  @override
  _CounterScreenState createState() => _CounterScreenState();
}

class _CounterScreenState extends State<CounterScreen> {
  int _counter = 0;

  void _incrementCounter() {
    setState(() {
      _counter++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Contador Simples'),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            Text('Você pressionou o botão esta quantidade de vezes:'),
            Text(
              '$_counter',
              style: Theme.of(context).textTheme.headline4,
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: _incrementCounter,
        tooltip: 'Incrementar',
        child: Icon(Icons.add),
      ),
    );
  }
}
```

Perceba que o método `setState` é usado para atualizar o estado do widget e reconstruir a interface do usuário com o novo valor do contador.

Também algo que chama atenção é o uso do widget `Scaffold`, que fornece uma estrutura básica para a tela, incluindo uma barra de aplicativo, corpo e botão flutuante.

## Gerenciadores de Estado

No Flutter, o gerenciamento de estado significa a forma como os dados que mudam ao longo do tempo são controlados e refletidos na interface do usuário. Existem várias abordagens para gerenciar o estado de aplicações Flutter, sendo o **Bloc (Business Logic Component)** uma das mais populares e robustas.

![Bloc](./assets/bloc.png)

O Bloc é um padrão que ajuda a separar a lógica de negócios da interface do usuário, facilitando a manutenção e o teste do código. Ele utiliza streams para gerenciar o fluxo de dados e eventos.

Ela pode ser implementada manualmente ou utilizando a biblioteca `flutter_bloc`, que fornece ferramentas e widgets para facilitar a integração do padrão Bloc em aplicações Flutter.

### Componentes do Bloc

![Bloc State Management](./assets/bloc-state-management.png)

O gerenciamento de estado com Bloc envolve três componentes principais:
1. **Events** - Representam as ações ou intenções do usuário, como clicar em um botão ou carregar dados.
2. **States** - Representam os diferentes estados da interface do usuário, como carregando, sucesso ou erro.
3. **Bloc** - A classe que recebe os eventos, processa a lógica de negócios e emite novos estados. Geralmente, o Bloc estende a classe `Bloc<Event, State>` da biblioteca `flutter_bloc`.
