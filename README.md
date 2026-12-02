# BCC-481-Parte-5

**Aluno:** João Pedro Andrade Carvalho
**Matrícula:** 22.2.4075
**Curso:** Ciência da Computação
**Disciplina:** BCC-481 — Programação Web

---

Site simples em **Django 5.1** + **Tailwind CSS** (CDN) + **SQLite**, executado em **Docker**.

## Parte 5 — Formulário HTML e o ciclo CRUD

Nesta parte o visitante passa a **publicar mensagens direto pela página**, sem
precisar do painel admin — implementando o **C** (Create) do CRUD:

- `home/forms.py` — `MensagemForm` (um `ModelForm` do model `Mensagem`), com o
  campo `tags` como texto livre separado por vírgula.
- `home/views.py` — view `nova_mensagem`: no **GET** mostra o formulário em
  branco; no **POST** valida, salva a mensagem, cria/reaproveita as tags com
  `slugify` + `get_or_create` e redireciona para a home (padrão
  **Post/Redirect/Get**), exibindo um aviso de sucesso (framework de *messages*).
- `home/urls.py` — nova rota `/nova/` (`name="nova_mensagem"`).
- `templates/home/nova.html` — template do formulário, protegido com
  `{% csrf_token %}` e exibindo os erros de validação de cada campo.
- `templates/home/index.html` — botão **+ Nova mensagem** e exibição das
  *flash messages*.

## Executar

```bash
docker compose up --build
```

Acesse http://localhost:8000

## Imagens do sistema em execução

Página inicial:

<img src="imgs/imagem1.png" alt="Página inicial" width="600">

<img src="imgs/imagem2.png" alt="Execução do sistema" width="600">

Formulário de nova mensagem (http://localhost:8000/nova/):

<img src="imgs/imagem3.png" alt="Formulário de nova mensagem" width="600">

Validação — campos obrigatórios em branco:

<img src="imgs/imagem4.png" alt="Formulário com erros de validação" width="600">

Mensagem publicada, com aviso de sucesso, categoria e tags:

<img src="imgs/imagem5.png" alt="Mensagem publicada com sucesso" width="600">

## Criar o usuário admin

Com o servidor rodando, em outro terminal:

```bash
docker compose exec web python manage.py createsuperuser
```

Painel: http://localhost:8000/admin/

## Migrations (após alterar models)

```bash
docker compose run --rm web python manage.py makemigrations
docker compose run --rm web python manage.py migrate
```

## Popular o banco com dados de exemplo (opcional)

```bash
docker compose exec web python manage.py seed
```

Também é possível inserir dados pelo shell do Django:

```bash
docker compose exec web python manage.py shell
```

## Parar

`Ctrl+C` e, para remover o container: `docker compose down`
