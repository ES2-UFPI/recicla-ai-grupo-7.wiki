# Diagrama de Implementação

Uma representação em diagrama do mapeamento físico da aplicação:

<img width="1100" height="534" alt="image" src="https://github.com/user-attachments/assets/c90a8bf3-fbe0-4f3e-ab91-e60e55f02b07" />


A aplicação mobile atua como cliente e se comunica com o servidor através de requisições HTTPS, utilizando uma API REST para enviar e receber dados. O servidor, por sua vez, é responsável por processar as requisições da aplicação e interagir com o banco de dados PostgreSQL, utilizando o protocolo nativo do PostgreSQL sobre TCP/IP para execução de queries e recuperação de informações.

Além disso, o servidor pode consumir dados de uma API externa, responsável por funcionalidades adicionais como geolocalização, transações e mapas, que complementam os serviços oferecidos ao cliente final. Essa arquitetura garante uma separação clara de responsabilidades, segurança na comunicação e escalabilidade na integração de novos serviços.

