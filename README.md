# 📚 BibliotecaWEB

Interface web para gerenciamento de livros, autores e usuários, desenvolvida com **HTML5, CSS3 e JavaScript puro**. A aplicação consome os endpoints da [BibliotecaAPI](https://github.com/GustavoSlv/BibliotecaAPI), construída com ASP.NET Core e SQL Server.

Este projeto foi criado para praticar a integração entre front-end e API REST, incluindo requisições HTTP com `fetch()`, autenticação com JWT, operações de cadastro e manutenção de registros, filtros, paginação e exportação para Excel.

## 🚀 Funcionalidades

### 📖 Livros

- Listagem de livros com informações do autor.
- Cadastro, edição e exclusão de livros.
- Pesquisa por **título, autor, ano de publicação e ID**.
- Pesquisa por intervalo de anos e paginação dos resultados.
- Confirmação da exclusão por meio de uma janela modal.
- Exportação para **Excel (`.xlsx`)**, usando os filtros aplicados de título, autor ou ano, sem limitar os registros à página exibida.

### ✍️ Autores

- Listagem, cadastro, edição e exclusão de autores.
- Pesquisa por nome ou ID.
- Paginação dos resultados.
- Confirmação antes da exclusão.
- Exportação para **Excel (`.xlsx`)** com filtro por nome, sem limitar os registros à página exibida.

> **Observação:** a exportação a partir de uma pesquisa por **ID** não está disponível nas páginas de livros e autores. A consulta por ID permanece disponível na interface.

### 🔐 Usuários e autenticação

- Tela de cadastro de usuários.
- Tela de login com a BibliotecaAPI.
- Armazenamento temporário do token JWT e de sua expiração em `sessionStorage`.
- Envio do token nos pedidos de cadastro, edição e exclusão.
- Mensagens de erro para sessões inválidas, expiradas ou operações não autorizadas.

> As permissões são determinadas pela **BibliotecaAPI**. Para executar operações protegidas, o usuário precisa ter a autorização exigida pelo back-end; estar logado, por si só, pode não ser suficiente.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura das páginas e formulários |
| CSS3 | Estilização e ajustes para telas menores |
| JavaScript | Interações, validações e manipulação do DOM |
| Fetch API | Comunicação HTTP com a BibliotecaAPI |
| `URLSearchParams` | Envio de filtros e paginação na query string |
| `sessionStorage` | Armazenamento do token e de sua expiração durante a sessão |
| Blob e `URL.createObjectURL()` | Download dos arquivos Excel retornados pela API |
| Git e GitHub | Versionamento do projeto |

Não é necessário instalar React, Vite, Axios ou pacotes npm para executar este front-end.

## 🖥️ Páginas disponíveis

| Arquivo | Finalidade |
|---|---|
| `Html/UsuarioLogin.html` | Login |
| `Html/UsuarioCadastro.html` | Cadastro de usuário |
| `Html/LivroGet.html` | Listagem, pesquisa, paginação e exportação de livros |
| `Html/LivroPost.html` | Cadastro e edição de livros |
| `Html/AutorGet.html` | Listagem, pesquisa, paginação e exportação de autores |
| `Html/AutorPost.html` | Cadastro e edição de autores |

## ⚙️ Como executar o projeto

### Pré-requisitos

- Navegador atualizado.
- Editor como **Visual Studio Code**, com a extensão **Live Server** (ou outro servidor HTTP local).
- [BibliotecaAPI](https://github.com/GustavoSlv/BibliotecaAPI) configurada e em execução.
- SQL Server e demais requisitos da API, conforme as instruções do repositório do back-end.

### 1. Obter os arquivos

Clone o repositório da BibliotecaWEB pelo endereço disponibilizado no GitHub ou baixe seu conteúdo em ZIP.

### 2. Iniciar a BibliotecaAPI

Antes de abrir o front-end, configure e execute a API seguindo o `README.md` do repositório [BibliotecaAPI](https://github.com/GustavoSlv/BibliotecaAPI).

**Importante:** o arquivo `appsettings.Development.json`, a conexão com SQL Server, a chave JWT e as migrations são configurações do **back-end**, não da BibliotecaWEB.

### 3. Conferir a URL da API

Os arquivos JavaScript deste projeto fazem requisições para:

```text
https://localhost:7002
```

Por exemplo:

```javascript
const apiUrl = "https://localhost:7002/api/Livros";
```

Se a BibliotecaAPI estiver em outra porta ou endereço, ajuste as URLs nos arquivos JavaScript da pasta `JavaScript/`, incluindo os arquivos de login e cadastro de usuários.

Se estiver usando HTTPS local, confirme que o certificado de desenvolvimento da API é confiável no navegador.

### 4. Conferir o CORS na API

A BibliotecaAPI deve permitir a origem do servidor local que executará a interface. Por exemplo, ao utilizar o Live Server:

```text
http://127.0.0.1:5500
```

ou

```text
http://localhost:5500
```

Se a porta ou o endereço forem diferentes, atualize a política de CORS no back-end. A origem precisa corresponder exatamente àquela usada pelo navegador.

### 5. Abrir a interface

No VS Code, abra a pasta `BibliotecaWEB` e inicie o **Live Server** a partir de:

```text
Html/UsuarioLogin.html
```

Após isso, faça login ou utilize a tela de cadastro. As páginas de listagem também podem ser abertas para consultar os dados públicos da API.

## 🔎 Exemplos de integração com a API

**Listagem de livros com paginação:**

```http
GET https://localhost:7002/api/Livros?PageNumber=1&PageSize=10
```

**Pesquisa por nome de autor:**

```http
GET https://localhost:7002/api/Autores?Nome=Machado&PageNumber=1&PageSize=10
```

**Exportação de livros filtrados por autor:**

```http
GET https://localhost:7002/api/Livros/exportar?AutorNome=Machado
```

**Exportação de autores filtrados por nome:**

```http
GET https://localhost:7002/api/Autores/exportar?Nome=Jorge
```

A API gera os arquivos `.xlsx`; a BibliotecaWEB recebe o resultado e inicia o download no navegador.

## 📷 Capturas de tela

As imagens abaixo mostram as principais telas e funcionalidades da BibliotecaWEB.

### Login e cadastro de usuários

**Tela de login**

![Tela de login da BibliotecaWEB](Imagens/login.png)

**Cadastro de usuário**

![Tela de cadastro de usuário da BibliotecaWEB](Imagens/cadastro-usuario.png)

### Gerenciamento de livros

**Listagem, filtros, paginação e botão de exportação para Excel**

![Listagem de livros da BibliotecaWEB](Imagens/listagem-livros.png)

**Cadastro de livros**

![Formulário de cadastro de livros](Imagens/cadastro-livros.png)

**Edição de livros**

![Formulário de edição de livros](Imagens/edicao-livros.png)

**Confirmação de exclusão**

![Modal de confirmação de exclusão de livros](Imagens/exclusao-livros.png)

### Gerenciamento de autores

**Listagem de autores**

![Listagem de autores da BibliotecaWEB](Imagens/listagem-autores.png)

**Edição de autores**

![Formulário de edição de autor](Imagens/edicao-autor.png)

## 🎯 Objetivo do projeto

A BibliotecaWEB foi desenvolvida como parte de um projeto pessoal de estudos e portfólio. Seu objetivo é demonstrar a construção de uma interface funcional que consome uma API REST criada separadamente, com uso de JavaScript puro, formulários, autenticação e operações de gerenciamento de dados.

## 🔗 Back-end

**BibliotecaAPI:** [github.com/GustavoSlv/BibliotecaAPI](https://github.com/GustavoSlv/BibliotecaAPI)

A interface depende da API para consultar e modificar os dados, autenticar usuários e gerar arquivos Excel.

## 👨‍💻 Desenvolvedor

**Gustavo Silva**  
GitHub: [@GustavoSlv](https://github.com/GustavoSlv)
