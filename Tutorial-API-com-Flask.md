
#Tutorial API com Flask

<img width="640" height="400" alt="image" src="https://github.com/user-attachments/assets/bb80ab57-4793-4973-a995-dd3e6bae3033" />


## O Flask
O Flask é **um microframework web escrito em Python**, conhecido por sua simplicidade, flexibilidade e facilidade de uso. Diferente de frameworks mais robustos, como o Django, o Flask não impõe uma estrutura rígida, permitindo que o desenvolvedor construa aplicações de forma mais livre e incremental.

Ele fornece os componentes essenciais para o desenvolvimento de aplicações web — como o sistema de rotas, suporte a templates (via Jinja2) e manipulação de requisições/respostas HTTP — enquanto mantém a possibilidade de integração com bibliotecas externas para recursos adicionais, como banco de dados, autenticação e APIs REST.

---

## 1. Configuração do Ambiente

Antes de iniciar, é importante preparar o ambiente de desenvolvimento para evitar conflitos de dependências. Recomenda-se o uso de um ambiente virtual.

### 1.1. Instalação do Python

* Certifique-se de ter o Python 3 instalado em seu sistema: [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/).
* Para verificar a instalação, execute no terminal:

```bash
python --version
```

### 1.2. Criando o Ambiente Virtual

* Navegue até a pasta do seu projeto e crie o ambiente virtual:

```bash
python -m venv venv
```

* Ative o ambiente virtual:

  * **macOS / Linux**:

    ```bash
    source venv/bin/activate
    ```
  * **Windows**:

    ```bash
    venv\Scripts\activate
    ```

### 1.3. Instalação do Flask

Com o ambiente virtual ativado, instale o Flask:

```bash
pip install Flask
```

---

## 2. Estrutura de Diretórios

A estrutura organizada do projeto separa o código Python dos arquivos estáticos (CSS, JS, imagens) e dos templates HTML.

```
seu_projeto/
├── venv/
├── app.py
├── static/
│   └── css/
│       └── styles.css
└── templates/
    └── index.html
```

* **app.py**: código principal da aplicação.
* **static/**: arquivos estáticos (CSS, JS, imagens).
* **templates/**: arquivos HTML renderizados pelo Flask.

---

## 3. Código da Aplicação (`app.py`)

```python
from flask import Flask, jsonify, render_template

app = Flask(__name__)

@app.route('/')
def home():
    return render_template('index.html')

@app.route('/api/data')
def get_data():
    data = {
        'nome': 'Notebook',
        'preco': 2500,
        'estoque': 15,
    }
    return jsonify(data)

if __name__ == '__main__':
    app.run(debug=True)
```

* `Flask(__name__)`: inicializa a aplicação.
* `@app.route('/')`: mapeia a função `home()` para a URL raiz.
* `render_template('index.html')`: renderiza a página HTML.
* `jsonify(data)`: retorna dados no formato JSON.
* `app.run(debug=True)`: executa o servidor em modo debug.

---

## 4. Frontend: HTML e CSS

### 4.1. Template HTML (`templates/index.html`)

```html
<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Minha API com Flask</title>
    <link rel="stylesheet" href="{{ url_for('static', filename='css/styles.css') }}">
</head>
<body>
    <h1>Bem-vindo à API!</h1>
    <p>Esta é a página inicial da nossa API criada com Flask.</p>
    <p>Acesse a rota <a href="/api/data">/api/data</a> para ver os dados em JSON.</p>
</body>
</html>
```

> `{{ url_for(...) }}` garante que o CSS seja corretamente carregado.

### 4.2. Estilo CSS (`static/css/styles.css`)

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f4;
    color: #333;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

h1 {
    color: #007BFF;
    font-size: 2.5em;
    text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
}

p {
    font-size: 1.2em;
    text-align: center;
    max-width: 600px;
    line-height: 1.5;
}

a {
    color: #0056b3;
    text-decoration: none;
    font-weight: bold;
}

a:hover {
    text-decoration: underline;
}
```

---

## 5. Como Executar a Aplicação

1. Ative o ambiente virtual.
2. No diretório do projeto, execute:

```bash
flask run
```

3. Acesse no navegador:

```
http://127.0.0.1:5000
```

---

## 6. Conclusão

O Flask oferece uma forma simples e flexível de criar aplicações web em Python, unindo leveza com extensibilidade. Sua proposta minimalista permite começar com poucos arquivos e crescer conforme a necessidade do projeto.

✅ Principais vantagens práticas:

* **Simplicidade**: fácil de aprender e ideal para iniciantes.
* **Flexibilidade:** integra-se facilmente a bancos de dados, bibliotecas e extensões.
* **Produtividade:** permite prototipagem rápida sem abrir mão da organização.
* **Escalabilidade:** atende tanto projetos pequenos quanto aplicações mais complexas.

O Flask é leve, flexível e ideal para prototipagem e desenvolvimento rápido de aplicações web.

**Links úteis:**

* [[Documentação Oficial do Flask](https://flask.palletsprojects.com/)](https://flask.palletsprojects.com/)
* [[Documentação do Jinja](https://jinja.palletsprojects.com/)](https://jinja.palletsprojects.com/)
* [[Tutoriais de Python](https://www.python.org/doc/)](https://www.python.org/doc/)

## Vídeo tutorial:

[Link do vídeo tutorial](https://www.youtube.com/watch?v=S019AO0WXz4)

