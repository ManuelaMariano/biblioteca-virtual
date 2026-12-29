# Biblioteca Virtual

Sistema web para controlar livros, usuários e empréstimos de uma biblioteca. Projeto acadêmico da FATEC Jaú, feito com Flask e MySQL.

![Lista de livros com situação e quantidade de exemplares](docs/bib-livros.png)

## Funcionalidades

- **Login** com senha guardada em hash e sessão assinada.
- **Painel** com o total de perfis, usuários, livros e empréstimos em andamento.
- **Livros:** cadastro completo, com capa, categoria, ISBN e quantidade.
- **Usuários e perfis:** cadastro com validação de CPF, celular, CEP e e-mail.
- **Empréstimos:** o empréstimo retira um exemplar do estoque e a devolução o repõe.
- **Proteção** contra CSRF, consultas SQL parametrizadas e envio de arquivos limitado a 2 MB.

| Painel | Empréstimos |
| --- | --- |
| ![Painel](docs/bib-dashboard.png) | ![Empréstimos](docs/bib-emprestimos.png) |

*Telas com dados fictícios.*

## Tecnologias

Python, Flask, Flask-WTF, Jinja, MySQL/MariaDB, Bootstrap 5.

## Como executar

Você precisa de Python 3 e de um servidor MariaDB, como o que vem no XAMPP.

1. Clone o projeto e instale as dependências:

   ```bash
   git clone https://github.com/ManuelaMariano/biblioteca-virtual.git
   cd biblioteca-virtual
   python -m venv venv
   venv\Scripts\activate        # Linux e macOS: source venv/bin/activate
   pip install -r requirements.txt
   ```

2. Execute o arquivo `banco.sql` no servidor (pelo phpMyAdmin, por exemplo). Ele cria o banco e as tabelas.

3. Copie `.env.example` para `.env` e preencha os dados do banco e a `SECRET_KEY`.

4. Crie o primeiro acesso. O banco começa vazio e o cadastro de usuários exige login. Troque a senha do exemplo antes de executar:

   ```bash
   python -c "from db import execute_insert as i; from werkzeug.security import generate_password_hash as g; p = i('INSERT INTO perfis (nome) VALUES (%s)', ('Administrador',)); i('INSERT INTO usuarios (nome, email, senha, perfil_id) VALUES (%s, %s, %s, %s)', ('Admin', 'admin@exemplo.com', g('TroqueEstaSenha1'), p))"
   ```

5. Inicie com `python app.py` e abra <http://127.0.0.1:5000>.

## Estrutura

```text
app.py            rotas e regras de cada tela
db.py             conexão e consultas ao banco
banco.sql         criação das tabelas
validacoes/       validação dos formulários
templates/        telas em Jinja
static/           estilos e capas enviadas
```

## Próximos passos

- [ ] Aceitar livros publicados antes de 1901, limite do tipo `YEAR` no banco.
- [ ] Usar os perfis para definir o que cada usuário pode fazer.
- [ ] Gravar o empréstimo e a baixa no estoque em uma única transação.
- [ ] Separar as rotas em blueprints e criar testes automatizados.

## Autoria

Manuela Mariano, com colaboração de Beatriz Monteiro.
