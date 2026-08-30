# API Connect

## 📌 Nome do projeto

**API Connect**

## 🎯 Objetivo da API

A API Connect foi desenvolvida como um MVP para disponibilizar uma API back-end organizada, acessível e de fácil integração. O projeto tem como objetivo fornecer endpoints para gerenciamento e consulta de dados, permitindo que outras aplicações possam consumir os recursos disponibilizados pela API.

A aplicação foi estruturada seguindo boas práticas de desenvolvimento, documentação e versionamento, facilitando sua manutenção e evolução por outros integrantes da equipe.

## 🛠️ Tecnologias utilizadas

* Node.js
* Express
* JavaScript
* Git
* GitHub
* JSON

## 📋 Pré-requisitos

Antes de executar o projeto, é necessário ter instalado:

* Node.js
* npm
* Git

## 🚀 Como executar o projeto localmente

### 1. Clonar o repositório

```bash
git clone https://github.com/SEU-USUARIO/api-connect-nome-sobrenome.git
```

### 2. Acessar a pasta do projeto

```bash
cd api-connect-nome-sobrenome
```

### 3. Instalar as dependências

```bash
npm install
```

### 4. Executar a aplicação

```bash
npm start
```

Caso o projeto utilize o modo de desenvolvimento:

```bash
npm run dev
```

Após a inicialização, a API estará disponível no endereço:

```text
http://localhost:3000
```

## 🔗 Endpoints da API

| Método | Endpoint            | Descrição                          | Exemplo                                       |
| ------ | ------------------- | ---------------------------------- | --------------------------------------------- |
| GET    | `/`                 | Verifica se a API está funcionando | `GET http://localhost:3000/`                  |
| GET    | `/api/recursos`     | Lista os recursos cadastrados      | `GET http://localhost:3000/api/recursos`      |
| GET    | `/api/recursos/:id` | Consulta um recurso específico     | `GET http://localhost:3000/api/recursos/1`    |
| POST   | `/api/recursos`     | Cadastra um novo recurso           | `POST http://localhost:3000/api/recursos`     |
| PUT    | `/api/recursos/:id` | Atualiza um recurso existente      | `PUT http://localhost:3000/api/recursos/1`    |
| DELETE | `/api/recursos/:id` | Remove um recurso                  | `DELETE http://localhost:3000/api/recursos/1` |

> **Observação:** substitua `/api/recursos` pelos endpoints reais desenvolvidos no projeto.

## 📤 Exemplo de requisição POST

```json
{
  "nome": "Exemplo",
  "descricao": "Descrição do recurso"
}
```

## 📥 Exemplo de resposta

```json
{
  "id": 1,
  "nome": "Exemplo",
  "descricao": "Descrição do recurso"
}
```

## 📁 Estrutura do projeto

```text
api-connect-nome-sobrenome/
├── node_modules/
├── src/
│   ├── routes/
│   ├── controllers/
│   └── ...
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── ...
```

A pasta `node_modules` é utilizada localmente para armazenar as dependências do projeto e não deve ser enviada ao GitHub.

## 🔒 .gitignore

O projeto utiliza um arquivo `.gitignore` para impedir o versionamento de arquivos e pastas que não devem ser enviados ao repositório.

Exemplo:

```text
node_modules/
.env
*.log
```

## 📌 Versionamento

O projeto utiliza **Git** para controle de versão e **GitHub** para armazenamento e compartilhamento do código-fonte.

Principais comandos utilizados:

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin URL_DO_REPOSITORIO
git push -u origin main
```

## 👩‍💻 Autora
Franciely Do Cabo Sabino
Projeto desenvolvido para fins acadêmicos.

Projeto desenvolvido para fins acadêmicos.
