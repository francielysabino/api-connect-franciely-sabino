Primeira versão da API Connect
# Clone o repositório
git clone <link-do-seu-repositorio>

# Acesse a pasta do projeto
cd api-connect

# Instale as dependências
npm install

# Inicie o servidor
node server.js


Exemplo de requisição — Criar usuário
POST /api/users
Content-Type: application/json

{
  "name": "Franciely",
  "email": "franciely@teste.com"
}

Resposta (201 Created):
{
  "data": {
    "id": 1,
    "name": "Franciely",
    "email": "franciely@teste.com"
  }
}

Exemplo de erro — Campo obrigatório ausente

Resposta (400 Bad Request):
{
  "error": "O campo \"email\" é obrigatório e deve ser uma string"
}


api-connect/
├── controllers/
│   └── userController.js   # Lógica de negócio das operações de usuário
├── routes/
│   └── userRoutes.js       # Definição dos endpoints e métodos HTTP
├── data/
│   └── users.js            # Estrutura de dados em memória (simulação de persistência)
├── server.js                # Ponto de entrada da aplicação
└── package.json
