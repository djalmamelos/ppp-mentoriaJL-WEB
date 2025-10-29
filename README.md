# PPP Mentoria JL - Web

Sistema web para gerenciamento de prêmios e sorteios. Esta aplicação fornece uma interface gráfica completa para interagir com a [API de Prêmios e Sorteios](https://github.com/djalmamelos/ppp-mentoriaJL).

## 📋 Descrição

Aplicação web desenvolvida em Node.js que permite gerenciar prêmios, registrar sorteios e visualizar estatísticas detalhadas dos ganhadores. O sistema foi projetado especificamente para facilitar o controle de prêmios distribuídos pela rádio Hits FM.

## ✨ Funcionalidades

### Gerenciamento de Prêmios
- ✅ Cadastro de novos prêmios com controle de quantidade
- 📦 Visualização de prêmios em estoque
- ✏️ Edição de informações dos prêmios
- 🗑️ Exclusão de prêmios

### Gerenciamento de Sorteios
- 🎉 Registro de ganhadores com informações detalhadas:
  - Gênero
  - Faixa etária
  - Bairro
  - Programa 
- 📊 Dashboard com estatísticas:
  - Distribuição por gênero
  - Distribuição por faixa etária
  - Distribuição por programa
  - Distribuição por bairro
- ✏️ Edição de registros de sorteios
- 🗑️ Exclusão de registros

### Autenticação
- 🔐 Sistema de login/logout
- 🛡️ Proteção de rotas com middleware de autenticação
- 👤 Gerenciamento de sessões

## 🛠️ Tecnologias Utilizadas

- **Node.js** - Ambiente de execução
- **Express.js** - Framework web
- **EJS** - Template engine para renderização de views
- **Express Session** - Gerenciamento de sessões
- **Axios** - Cliente HTTP para comunicação com a API
- **Bulma CSS** - Framework CSS para interface responsiva

## 📋 Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn
- [API de Prêmios e Sorteios](https://github.com/djalmamelos/ppp-mentoriaJL) rodando na porta 3000

## 🚀 Instalação

1. Clone o repositório:
```bash
git clone https://github.com/djalmamelos/ppp-mentoriaJL-WEB.git
cd ppp-mentoriaJL-WEB
```

2. Instale as dependências:
```bash
npm install
```

3. Certifique-se de que a API está rodando:
```bash
# A API deve estar disponível em http://localhost:3000/api
```

4. Inicie a aplicação:
```bash
npm start
```

5. Acesse no navegador:
```
http://localhost:4000
```

## 📁 Estrutura do Projeto

```
ppp-mentoriaJL-WEB/
├── web/
│   ├── public/          # Arquivos estáticos (CSS, JS, imagens)
│   ├── routes/          # Rotas da aplicação
│   ├── views/           # Templates EJS
│   │   ├── partials/    # Componentes reutilizáveis
│   │   ├── login.ejs
│   │   ├── premios.ejs
│   │   ├── sorteios.ejs
│   │   └── ...
│   └── index.js         # Arquivo principal do servidor
├── package.json
└── README.md
```

## 🔗 Dependências da API

Esta aplicação web depende da API de backend para funcionar. Certifique-se de que os seguintes endpoints estão disponíveis:

- `POST /api/auth/login` - Autenticação
- `GET /api/premios` - Listar prêmios
- `POST /api/premios` - Criar prêmio
- `PATCH /api/premios/:id` - Editar prêmio
- `DELETE /api/premios/:id` - Excluir prêmio
- `GET /api/sorteios` - Listar sorteios
- `POST /api/sorteios` - Registrar sorteio
- `PATCH /api/sorteios/:id` - Editar sorteio
- `DELETE /api/sorteios/:id` - Excluir sorteio

## 🔐 Autenticação

O sistema utiliza sessões para gerenciar a autenticação dos usuários. As credenciais devem ser configuradas através da API backend.

## 🎨 Interface

A interface foi desenvolvida utilizando o framework Bulma CSS, garantindo:
- Design responsivo
- Navegação intuitiva
- Formulários amigáveis
- Dashboards informativos

## 📝 Scripts Disponíveis

```bash
npm start      # Inicia a aplicação na porta 4000
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

## 📄 Licença

Este projeto foi desenvolvido como parte do programa de mentoria.

## 👨‍💻 Autor

**Djalma Melos**
- GitHub: [@djalmamelos](https://github.com/djalmamelos)

## 🔗 Links Relacionados

- [API Backend](https://github.com/djalmamelos/ppp-mentoriaJL)

---

**Nota:** Esta aplicação é parte de um sistema completo de gerenciamento de prêmios e sorteios. Para funcionar corretamente, é necessário que a API backend esteja rodando e acessível.