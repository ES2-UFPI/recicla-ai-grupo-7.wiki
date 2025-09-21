# Detalhamento dos Módulos

O sistema do **Recicla Aí** é composto por vários módulos, cada um responsável por uma funcionalidade específica. 

![Diagrama de Arquitetura Geral](./assets/arquitetura-geral.png)

A seguir, detalhamos cada módulo idealizado para o sistema:

## Módulos do Lado do Servidor (backend)

![Diagrama do Servidor](./assets/arquitetura-backend.png)

1. **Autenticação** - Gerenciamento de registro e login de usuários.
    - O módulo de autenticação é responsável por garantir que apenas usuários autorizados possam acessar o sistema. Ele inclui funcionalidades como registro de novos usuários, login, recuperação de senha e verificação de identidade.
    - A implementação desse sistema pode ser feita utilizando gerenciadores de estado que guardam tokens de autenticação gerados pelo backend, garantindo a segurança e a integridade das sessões dos usuários.
2. **Usuário** - Gestão de perfis e informações dos usuários.
    - Este módulo permite que os usuários criem e atualizem seus perfis, visualizem seu histórico de atividades e gerenciem suas preferências dentro do aplicativo.
    - Todos os dados do usuário são armazenados de forma segura no banco de dados, e o módulo oferece uma interface intuitiva para facilitar a navegação e a interação dos usuários com suas informações pessoais.
3. **Coleta** - Coordenação e agendamento de coletas de resíduos.
    - O módulo de coleta é responsável por gerenciar as solicitações de coleta de resíduos feitas pelos usuários. Ele permite que os usuários agendem coletas, visualizem o status das solicitações.
    - A integração com sistemas de geolocalização pode ser utilizada para otimizar as rotas dos coletores, garantindo eficiência e rapidez na coleta dos materiais recicláveis.
4. **Sistema Monetário** - Gestão de recompensas e transações financeiras.
    - Este módulo gerencia o sistema de recompensas do aplicativo, permitindo que os usuários acumulem pontos por suas atividades de reciclagem e os troquem por benefícios.
    - Além disso, o módulo também lida com transações financeiras entre usuários, coletores e recicladoras, garantindo a segurança e a transparência em todas as operações.
5. **Notificações** - Envio de alertas e atualizações para os usuários.
    - O módulo de notificações é responsável por manter os usuários informados sobre eventos importantes, como confirmações de coleta, atualizações de status e promoções especiais.
    - As notificações podem ser enviadas por meio de push notifications, e-mails ou mensagens dentro do aplicativo, garantindo que os usuários estejam sempre atualizados sobre suas atividades.
6. **Educação Ambiental** - Fornecimento de conteúdo educativo sobre reciclagem.
    - Este módulo oferece aos usuários acesso a uma variedade de recursos educativos, incluindo artigos, vídeos e quizzes sobre práticas de reciclagem e sustentabilidade.
    - O objetivo é aumentar a conscientização dos usuários sobre a importância da reciclagem e incentivá-los a adotar hábitos mais sustentáveis em suas vidas diárias.
7. **Relatórios e Análises** - Geração de relatórios e análises sobre as atividades.
    - O módulo de relatórios e análises fornece insights detalhados sobre as atividades dos usuários, a eficiência das coletas e o impacto ambiental do aplicativo.
    - Ele permite que administradores e recicladoras visualizem dados importantes por meio de dashboards interativos, facilitando a tomada de decisões informadas para melhorar o sistema.
8. **Mapa e Geolocalização** - Integração com mapas para localização de pontos de coleta.
    - Este módulo integra funcionalidades de mapas e geolocalização para ajudar os usuários a localizar pontos de coleta próximos, visualizar rotas de coleta e monitorar a localização dos coletores em tempo real.
    - A utilização de APIs de mapas, como Google Maps ou OpenStreetMap, pode ser implementada para fornecer uma experiência de usuário rica e interativa.
9. **Chat Simplificado** - Comunicação entre usuários, coletores e recicladoras.
    - O módulo de chat simplificado permite a comunicação direta entre usuários, coletores e recicladoras dentro do aplicativo. Ele facilita a troca de informações, esclarecimento de dúvidas e coordenação de coletas.
    - A implementação pode incluir funcionalidades básicas de mensagens, como envio de texto, garantindo uma comunicação eficiente.
10. **Suporte** - Atendimento ao cliente e resolução de problemas.
    - Este módulo oferece suporte aos usuários, permitindo que eles entrem em contato com a equipe de atendimento ao cliente para resolver problemas, tirar dúvidas e fornecer feedback sobre o aplicativo.
    - Funcionalidades como FAQs, chat de suporte e formulários de contato podem ser incluídas para garantir que os usuários recebam a assistência necessária de forma rápida e eficiente.

11. **Repository** - Módulo que abstrai a camada de acesso a dados, permitindo que o sistema interaja com o banco de dados de forma independente da tecnologia utilizada.
    - Por exemplo, um repositório de usuários pode fornecer métodos para buscar, adicionar, atualizar e deletar usuários, sem expor os detalhes de como esses dados são armazenados ou recuperados.
    
    - O Repository será construído utilizando as funções geradas pelo sqlc para realizar operações de consultas necessárias.

## Módulos Relacionados à Banco de Dados
O banco de dados é uma parte crucial do sistema, sendo responsável por persistir todas as informações necessárias para o funcionamento do aplicativo. 

![Diagrama do Banco de Dados](./assets/arquitetura-banco-de-dados.png)

O uso de queries SQL diretamente no código pode ser evitado com a utilização de ferramentas como sqlc, que geram funções específicas para interagir com o banco de dados, melhorando a segurança e a manutenção do código.

Uma nota importante é que a vantagem do sqlc em relação ao uso de ORMs (Object-Relational Mappers) é que ele permite um controle mais direto e eficiente sobre as consultas SQL, evitando a complexidade e o overhead que os ORMs podem introduzir. Com o sqlc, os desenvolvedores podem escrever consultas SQL otimizadas e específicas para suas necessidades, enquanto ainda se beneficiam da geração automática de código para interagir com o banco de dados.

Os principais módulos relacionados ao banco de dados incluem:
- **Módulo de Funções SQL** - Responsável por todas as operações de leitura e escrita no banco de dados, geradas pelo sqlc.
- **Banco de Dados** - Estrutura física onde todas as informações do sistema são armazenadas, utilizando PostgreSQL como sistema de gerenciamento de banco de dados relacional.

## Módulos do Lado do Cliente (frontend)
O frontend do aplicativo é desenvolvido utilizando Flutter, proporcionando uma interface amigável e responsiva para os usuários.

![Diagrama do Servidor](./assets/arquitetura-frontend.png)

Os principais módulos do frontend incluem:
- **Interface do Usuário** - Componentes visuais que permitem a interação dos usuários com o aplicativo.
- **Gerenciamento de Estado** - Módulos que controlam o estado da aplicação, garantindo que as informações sejam atualizadas e sincronizadas corretamente.

- **Autenticação** - Módulo que lida com o registro, login e gerenciamento de sessões dos usuários.

- **Middlewares** - Camada intermediária que gerencia a comunicação entre o frontend e o backend, incluindo chamadas de API e tratamento de respostas.

## Diagramas
### Diagrama de Usuários
Segue abaixo o diagrama de usuários, ilustrando as interações, atributos e métodos.

![Diagrama de Usuários](./assets/diagrama-usuario.png)

### Diagrama de Coleta
Segue abaixo o diagrama de coleta, ilustrando as interações, atributos e métodos.
![Diagrama de Coleta](./assets/diagrama-coleta.png)

## Padrões de Projeto Utilizados
1. **Facade** - Usado para simplificar a interface de comunicação entre os módulos do sistema, facilitando a interação e reduzindo a complexidade.

    Abstrai a complexidade de um subsistema, fornecendo uma interface simplificada. Por exemplo, um módulo de autenticação pode atuar como uma fachada para gerenciar o login, registro e recuperação de senha, encapsulando a lógica complexa por trás de uma interface simples.
2. **Dependency Injection** - Implementado para gerenciar as dependências entre os componentes do sistema, promovendo a modularidade e facilitando os testes.
    
    Basicamente, com o Dependency Injection, as dependências de um objeto são fornecidas externamente, em vez de serem criadas internamente. Isso permite que diferentes implementações sejam injetadas conforme necessário, facilitando a troca de componentes e a realização de testes unitários.
3. **Repository Pattern** - Utilizado para abstrair a camada de acesso a dados, permitindo que o sistema interaja com o banco de dados de forma independente da tecnologia utilizada.
    Por exemplo, um repositório de usuários pode fornecer métodos para buscar, adicionar, atualizar e deletar usuários, sem expor os detalhes de como esses dados são armazenados ou recuperados.
    
    O sqlc não exatamente implementa o Repository Pattern, mas ele gera funções que podem ser usadas dentro de um repositório para interagir com o banco de dados. Assim, você pode criar uma camada de repositório que utiliza essas funções geradas para realizar operações de CRUD (Create, Read, Update, Delete) e outras consultas necessárias.
4. **Singleton** - Aplicado para garantir que certas classes tenham apenas uma única instância ao longo do ciclo de vida do aplicativo, como gerenciadores de estado ou conexões com o banco de dados.
    
    Por exemplo, um gerenciador de autenticação pode ser implementado como um Singleton para garantir que todas as partes do aplicativo utilizem a mesma instância, mantendo a consistência dos dados de autenticação.