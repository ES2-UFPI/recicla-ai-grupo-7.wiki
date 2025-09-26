# Tutorial de Python + Flask

O **Flask** é um microframework web escrito em Python, ideal para criar APIs REST e aplicações web de forma simples e rápida. Ele foi escolhido para o backend do Recicla Aí por sua flexibilidade, facilidade de integração com bancos de dados e curva de aprendizado suave.

---

## Instalação do Ambiente

### 1. Instale o Python

Baixe e instale o Python 3 em [python.org](https://www.python.org/downloads/).

Verifique a instalação:
```bash
python --version
```

### 2. Crie um ambiente virtual

No terminal, dentro da pasta do projeto:
```bash
python -m venv venv
```
Ative o ambiente virtual:

- **Windows**:
  ```bash
  venv\Scripts\activate
  ```
- **Linux/macOS**:
  ```bash
  source venv/bin/activate
  ```

### 3. Instale o Flask

Com o ambiente virtual ativado:
```bash
pip install Flask
```

---

## Estrutura de Pastas Recomendada

```
meu_projeto/
├── venv/
├── app.py
├── static/
│   └── css/
│       └── styles.css
└── templates/
    └── index.html
```
- `app.py`: código principal da aplicação Flask.
- `static/`: arquivos estáticos (CSS, JS, imagens).
- `templates/`: arquivos HTML renderizados pelo Flask.

---

## Exemplo Básico de API com Flask

```python
# app.py
from flask import Flask, jsonify, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

@app.route('/api/usuario')
def usuario():
    return jsonify({
        "nome": "Maria",
        "pontos": 120,
        "nivel": "Reciclador"
    })

if __name__ == '__main__':
    app.run(debug=True)
```

- `@app.route('/')`: rota principal, retorna página HTML.
- `@app.route('/api/usuario')`: rota de API, retorna JSON.

---

## Exemplo de Template HTML

```html
<!-- templates/index.html -->
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Recicla Aí - Backend Flask</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>
    <h1>Bem-vindo ao backend Flask!</h1>
    <p>Consulte <a href="/api/usuario">/api/usuario</a> para ver dados em JSON.</p>
</body>
</html>
```

---

## Como Executar

1. Ative o ambiente virtual.
2. Execute:
   ```bash
   flask run
   ```
3. Acesse [http://127.0.0.1:5000](http://127.0.0.1:5000) no navegador.

---

## Dicas e Boas Práticas

- Use ambientes virtuais para isolar dependências.
- Separe rotas, modelos e configurações em arquivos diferentes conforme o projeto cresce.
- Utilize o Flask com SQLAlchemy para integração com bancos de dados.
- Para APIs REST maiores, considere usar Flask Blueprints.

---

## Conclusão

O Flask é uma ferramenta poderosa para construir APIs e aplicações web em Python, combinando simplicidade com flexibilidade. Sua integração com outras bibliotecas e facilidade de uso tornam o desenvolvimento backend ágil e organizado.

---

## Links úteis

- [Documentação Flask](https://flask.palletsprojects.com/)
- [Documentação Python](https://docs.python.org/3/)
- [Flask Mega-Tutorial](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)
