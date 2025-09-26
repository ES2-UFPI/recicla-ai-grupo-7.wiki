# Padrões de Projeto

Os padrões de projeto são soluções reutilizáveis para problemas recorrentes de arquitetura e design de software. No desenvolvimento do **Recicla Aí**, dois padrões principais foram adotados para garantir modularidade, flexibilidade e facilidade de manutenção: **Facade** e **Dependency Injection**.

---

## 1. Facade

O padrão **Facade** tem como objetivo simplificar a interface de comunicação entre módulos complexos do sistema, tornando a interação mais intuitiva e reduzindo o acoplamento entre componentes.

### Por que usar Facade?

Em sistemas grandes, como o Recicla Aí, diversos subsistemas possuem regras e fluxos internos complexos. O Facade atua como uma "fachada", oferecendo uma interface única e simplificada para operações que, internamente, podem envolver múltiplos módulos.

### Exemplos de uso no projeto

- **Sistema de Notificações:** O Facade pode expor métodos simples como `enviarNotificacao(usuario, mensagem)`, enquanto internamente gerencia o envio por push, e-mail ou mensagens no app.
- **Sistema de Recompensas:** O Facade pode oferecer métodos como `adicionarPontos(usuario, quantidade)`, abstraindo toda a lógica de cálculo, validação e registro de recompensas.

### Benefícios

- Reduz a complexidade para quem utiliza o subsistema.
- Facilita a manutenção e evolução do código.
- Centraliza regras de negócio, evitando duplicidade.

---

## 2. Dependency Injection

O padrão **Dependency Injection (DI)** permite que as dependências de um componente sejam fornecidas externamente, ao invés de serem criadas internamente. Isso aumenta a flexibilidade e facilita a troca de implementações.

### Por que usar Dependency Injection?

Ao utilizar DI, é possível trocar facilmente componentes do sistema, como bancos de dados, serviços de autenticação ou módulos de envio de notificações, sem alterar o código que depende deles. Isso é especialmente útil para testes, onde podemos injetar versões simuladas (mocks) dos serviços.

### Exemplos de uso no projeto

- **Banco de Dados:** O backend pode receber uma instância do repositório PostgreSQL em produção, ou um repositório simulado durante testes.
- **Serviços de Notificação:** O módulo de notificações pode receber diferentes implementações (push, e-mail, SMS) conforme o ambiente ou necessidade.

### Benefícios

- Facilita testes automatizados (mocking).
- Permite maior modularidade e desacoplamento.
- Torna o sistema mais flexível para futuras mudanças.

---

## Conclusão

A adoção dos padrões **Facade** e **Dependency Injection** no Recicla Aí garante um sistema mais organizado, escalável e fácil de manter. Eles promovem boas práticas de engenharia de software, tornando o desenvolvimento mais eficiente e seguro.

---

## Links úteis

- [Facade Pattern - Refactoring Guru](https://refactoring.guru/design-patterns/facade)
- [Dependency Injection - Martin Fowler](https://martinfowler.com/articles/injection.html)
