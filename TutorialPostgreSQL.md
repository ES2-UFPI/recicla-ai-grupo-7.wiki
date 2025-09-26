# Tutorial de PostgreSQL

PostgreSQL é um banco de dados relacional open source, com boas extensões, escalabilidade, e recursos avançados. 
Aqui está um tutorial simples de como instalar e usar o PostgreSQL.

---

# Instalando PostgreSQL

## Windows

1. Baixe em [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/).
2. Execute o instalador (EDB) e siga as etapas.
3. O **pgAdmin** é instalado junto, mas também pode usar o **psql** no terminal.

---

## Linux (Ubuntu/Debian)

### PostgreSQL

```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo service postgresql start
sudo -i -u postgres
psql
```

### pgAdmin 

```bash
curl https://www.pgadmin.org/static/packages_pgadmin_org.pub | sudo apt-key add
sudo sh -c 'echo "deb https://ftp.postgresql.org/pub/pgadmin/pgadmin4/apt/$(lsb_release -cs) pgadmin4 main" > /etc/apt/sources.list.d/pgadmin4.list && apt update'
sudo apt install pgadmin4-desktop
```

---

## Verificar

```bash
psql --version
```

---


Para uma demonstração básica do PostgreSQL, farei operações simples de CRUD em um banco simples de teste.

No pgAdmin, entre em Servers -> PostgreSQL 17 -> Databases. Pressione `Alt + Shift + N` para criar um novo banco de dados. Nesse caso, criaremos um banco chamado "tutorial".

Clique no banco e pressione `Alt + Shift + Q` para abrir uma aba onde queries poderão ser realizadas. 

Este é um comando que criará uma nova tabela chamada users
```
CREATE TABLE users (
  id_usuario INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  nome VARCHAR(50) NOT NULL,
  email VARCHAR(50) NOT NULL,
  telefone VARCHAR(20)
);
```

Nessa tabela, há uma chave primária `id_usuario`, do tipo INT, gerada pelo próprio PostgreSQL. Há também colunas para nome, email e telefone, sendo que o telefone é opcional. 

Para inserir alguns usuários à tabela, o seguinte comando pode ser usado:

```
INSERT INTO users(nome, email, telefone)
VALUES 
    ('carlos', 'carlos@example.com', '91111-2222'),
    ('joao', 'joaozinho@example.com', '91221-2112'),
    ('maria', 'maria@example.com', '91234-4321');
```

Para realizar a leitura, pode ser feito:

```
SELECT * FROM users;
```

Isso retornará toda a tabela. Para extrair uma coluna ou linha específica, pode ser feito:

```
SELECT * FROM users WHERE nome = 'joao';

SELECT nome FROM users WHERE id_usuario = 3;
```

Para a atualização da tabela, pode ser feito, por exemplo:

```
UPDATE users
SET email = 'joaozao@example.com'
WHERE id_usuario = 2;
```

E para deletar uma linha, pode ser feito:
```
DELETE FROM users
WHERE id_usuario = 1;
```

Com isso, foram realizadas as operações de create, read, update e delete, todo o básico do uso do PostgreSQL.

## Conclusão  

O **PostgreSQL** se destaca como um banco de dados completo, gratuito e de código aberto, oferecendo confiabilidade, desempenho e flexibilidade.  
Sua compatibilidade com o padrão SQL, suporte a consultas complexas e extensibilidade permitem atender desde pequenos projetos até aplicações corporativas de grande escala.  
Além disso, a comunidade ativa e a ampla documentação tornam o PostgreSQL uma solução segura e sustentável para o longo prazo.  

---

## Link do Youtube
https://youtu.be/h6yoitVxdQs