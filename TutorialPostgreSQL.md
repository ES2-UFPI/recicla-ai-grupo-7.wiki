# Tutorial de PostgreSQL

Perfeito. Aqui está o README reestruturado no formato que você pediu:

---

# Instalando PostgreSQL

## Windows

1. Acesse [https://www.postgresql.org/download/windows/](https://www.postgresql.org/download/windows/).
2. Baixe o instalador recomendado (fornecido pela **EDB**).
3. Execute o arquivo `.exe`.
4. Escolha:

   * Pasta de instalação
   * Senha para o usuário padrão `postgres`
   * Porta de acesso (padrão: 5432)
5. Conclua a instalação.
6. Use o **pgAdmin** ou o **psql** no terminal para conectar-se.

---

## Linux (Ubuntu/Debian)

1. Atualize os pacotes:

   ```bash
   sudo apt update
   ```
2. Instale o PostgreSQL:

   ```bash
   sudo apt install postgresql postgresql-contrib
   ```
3. Inicie o serviço:

   ```bash
   sudo service postgresql start
   ```
4. Acesse o console:

   ```bash
   sudo -i -u postgres
   psql
   ```

---
## Verificando a instalação

Em qualquer sistema, execute:

```bash
psql --version
```

Se a versão for exibida, o PostgreSQL foi instalado corretamente.

---
