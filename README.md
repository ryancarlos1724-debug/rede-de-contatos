# Rede de Contatos

Aplicação web para receber e consultar contatos. Qualquer pessoa preenche um formulário público, e só quem tem a senha de administrador vê, pesquisa e exclui os cadastros.

Este projeto faz parte da [documentação da minha evolução](https://github.com/ryancarlos1724-debug) como estudante de Desenvolvimento Web.

## Funcionalidades

**Formulário público** (`/`)
- Cadastro de nome, telefone, cidade, descrição, responsável e contato do responsável
- Aviso na tela quando o envio dá certo ou falha

**Área administrativa** (`/admin.html`)
- Acesso por senha, conferida no servidor
- Lista com os contatos mais recentes primeiro
- Pesquisa por nome, cidade ou responsável
- Exclusão com confirmação

## Tecnologias

- **Interface:** HTML, CSS e JavaScript, sem framework
- **Servidor:** Node.js e Express 5
- **Banco de dados:** Supabase (PostgreSQL)

## O que pratiquei

- Criar uma API com rotas para listar, cadastrar e excluir
- Ligar o servidor a um banco de dados
- Guardar chaves e senha em variáveis de ambiente, fora do código
- Validar e limitar os dados no servidor, além do formulário
- Tratar os textos recebidos antes de mostrar na página, para evitar código malicioso (XSS)

## API

| Método | Rota | Acesso | O que faz |
|---|---|---|---|
| `GET` | `/contatos` | Senha | Lista os contatos |
| `POST` | `/contatos` | Público | Cadastra um contato (nome e telefone obrigatórios) |
| `DELETE` | `/contatos/:id` | Senha | Exclui um contato |

As rotas protegidas recebem a senha no cabeçalho `x-admin-password`.

## Rodar no computador

Precisa do [Node.js](https://nodejs.org) 20 ou mais novo e de um projeto no [Supabase](https://supabase.com).

**1. Baixe o projeto e instale as dependências**

```bash
git clone https://github.com/ryancarlos1724-debug/rede-de-contatos.git
cd rede-de-contatos
npm install
```

**2. Crie a tabela no SQL Editor do Supabase**

```sql
create table contatos (
  id bigint generated always as identity primary key,
  nome text not null,
  telefone text not null,
  cidade text,
  descricao text,
  responsavel text,
  contato_responsavel text
);

alter table contatos enable row level security;
```

Com o RLS ligado e sem políticas, a tabela só é acessada pelo servidor, que usa a chave secreta.

**3. Crie um arquivo `.env` na pasta do projeto**

```env
SUPABASE_URL=endereço do seu projeto
SUPABASE_SECRET_KEY=chave secreta do seu projeto
ADMIN_PASSWORD=senha da área administrativa
```

A chave secreta dá acesso total ao banco. O `.env` já está no `.gitignore` e nunca deve ser publicado.

**4. Inicie o servidor**

```bash
node server.js
```

Abra `http://localhost:3000` para o formulário e `http://localhost:3000/admin.html` para a área administrativa.

## Organização

```
server.js            servidor, API e acesso ao banco
public/index.html    formulário público
public/script.js     envio do formulário
public/admin.html    área administrativa
public/admin.js      lista, pesquisa e exclusão
public/style.css     visual das páginas
```
