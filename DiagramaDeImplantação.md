# Diagrama de Implementação

Uma representação em diagrama do mapeamento físico da aplicação:

<img width="1084" height="536" alt="image" src="https://github.com/user-attachments/assets/d6cae3df-12e7-4bc4-9bb8-46e424bc00fd" />


A aplicação mobile atua como cliente e se comunica com o servidor através de requisições HTTPS, utilizando uma API REST para enviar e receber dados. O servidor, por sua vez, é responsável por processar as requisições da aplicação e interagir com o banco de dados PostgreSQL, utilizando o protocolo nativo do PostgreSQL sobre TCP/IP para execução de queries e recuperação de informações.

Além disso, o servidor pode consumir dados de uma API externa, responsável por funcionalidades adicionais como geolocalização, transações e mapas, que complementam os serviços oferecidos ao cliente final. Essa arquitetura garante uma separação clara de responsabilidades, segurança na comunicação e escalabilidade na integração de novos serviços.

