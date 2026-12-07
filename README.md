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

Os espaços abaixo estão reservados para inserir imagens das etapas. Substitua
cada indicação pela captura correspondente, por exemplo:
`![Descrição da imagem](URL_DA_IMAGEM)`.

### Parte 1 — Aplicação inicial

Projeto Django em execução e primeira página da aplicação.

**Imagem para inserir:** captura da aplicação em execução.

### Parte 2 — Páginas e painel administrativo

Página inicial, página **Sobre** e gerenciamento de mensagens pelo Django
Admin.

**Imagem para inserir:** página inicial.  
**Imagem para inserir:** mensagens no painel administrativo.  
**Imagem para inserir:** página **Sobre**.

### Parte 3 — Categorias

Cadastro e consulta de categorias relacionadas às mensagens.

**Imagem para inserir:** categorias cadastradas pelo terminal.

### Parte 4 — Tags

Inclusão de tags e associação delas às mensagens, visíveis também no painel
administrativo.

**Imagem para inserir:** mensagens e tags no painel administrativo.

### Parte 5 — Criação pública de mensagens (06/12/2026)

Formulário público para publicar mensagens, incluindo título, conteúdo, autor,
categoria e tags separadas por vírgulas.

**Tela de mensagens**

<img width="1903" height="1022" alt="Tela de mensagens da 5ª entrega" src="https://github.com/user-attachments/assets/7fdb0406-4a2d-4c7d-b64e-de1c8a470bc8" />

**Tela de nova mensagem**

<img width="922" height="972" alt="Tela de nova mensagem da 5ª entrega" src="https://github.com/user-attachments/assets/298a2de3-0f4f-4ff9-9845-dd69fb38d58b" />

### Parte 6 — Edição e remoção (CRUD completo)

Edição de mensagens existentes, atualização das tags e remoção protegida por
uma página de confirmação. A remoção efetiva acontece somente ao confirmar
pelo formulário POST.

**Imagem para inserir:** formulário de edição preenchido.  
**Imagem para inserir:** confirmação antes de remover.  
**Imagem para inserir:** listagem após a remoção.  
**Imagem para inserir:** validação do formulário ou página 404.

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
