# Projeto Django — CRUD de mensagens

Projeto desenvolvido para a disciplina de Programação Web (BCC-481), no curso
de Ciência da Computação da UFOP.

- **Aluno:** Vinícius Nunes dos Anjos
- **Tecnologias:** Python 3.12, Django 5.1.3, SQLite, Docker Compose e Tailwind CSS

## Sobre o projeto

Aplicação web de mensagens construída em etapas. A página inicial lista as
mensagens cadastradas, e a interface pública permite criar, editar e remover
registros sem precisar acessar o painel administrativo.

O projeto também inclui páginas informativas, gerenciamento de categorias e
tags, formulários validados e confirmação antes da remoção de uma mensagem.

## Funcionalidades

- Listagem de mensagens com título, conteúdo, autor, categoria, tags e data.
- Páginas inicial e **Sobre**, além do painel administrativo do Django.
- Cadastro e associação de categorias e tags às mensagens.
- Criação pública de mensagens com formulário validado; tags podem ser
  informadas separadas por vírgulas.
- Edição de mensagens com formulário preenchido com os dados atuais, incluindo
  as tags.
- Remoção com página de confirmação; a exclusão só acontece por POST.
- Página 404 para mensagens inexistentes e proteção CSRF nos formulários.

## Evolução do projeto e capturas de tela

### Parte 1 — Aplicação inicial

Projeto Django em execução e primeira página da aplicação.
https://github.com/Vianjus/demo_django/tree/bcc481-django-parte1

### Parte 2 — Páginas e painel administrativo

Página inicial, página **Sobre** e gerenciamento de mensagens pelo Django
Admin.
https://github.com/Vianjus/demo_django/tree/bcc481-django-parte2

### Parte 3 — Categorias

Cadastro e consulta de categorias relacionadas às mensagens.
https://github.com/Vianjus/demo_django/tree/bcc481-django-parte3

### Parte 4 — Tags

Inclusão de tags e associação delas às mensagens, visíveis também no painel
administrativo.
https://github.com/Vianjus/demo_django/tree/bcc481-django-parte4

### Parte 5 — Criação pública de mensagens (06/12/2026)

Formulário público para publicar mensagens, incluindo título, conteúdo, autor,
categoria e tags separadas por vírgulas.
https://github.com/Vianjus/demo_django/tree/bcc481-django-parte5

### Parte 6 — Edição e remoção (CRUD completo)

Edição de mensagens existentes, atualização das tags e remoção protegida por
uma página de confirmação. A remoção efetiva acontece somente ao confirmar
pelo formulário POST.

Formulário de edição preenchido.  
<img width="940" height="961" alt="image" src="https://github.com/user-attachments/assets/046e8164-23be-445d-858b-791017e46672" />

Confirmação antes de remover.  
<img width="1125" height="561" alt="image" src="https://github.com/user-attachments/assets/1c73bacf-6494-4041-b6bb-61c98b1978c3" />

Listagem após a remoção.  
<img width="963" height="933" alt="image" src="https://github.com/user-attachments/assets/aefb2c7f-5682-4ce7-9c93-32865268e363" />

Validação do formulário ou página 404.
<img width="1463" height="702" alt="image" src="https://github.com/user-attachments/assets/ff402ee0-0a84-499b-83d1-d0afcfe5be9e" />

## Como executar

É necessário ter Docker e Docker Compose instalados.

Na raiz do projeto, execute:

```bash
docker compose up --build
```

Acesse [http://localhost:8000](http://localhost:8000).

Para parar a aplicação, use `Ctrl+C`. Para remover o container:

```bash
docker compose down
```

## Estrutura principal

- `core/`: configurações e URLs do projeto Django.
- `home/`: modelos, formulários, views e rotas da aplicação.
- `templates/home/`: páginas HTML da aplicação.
- `db.sqlite3`: banco de dados SQLite.
