# 🚀 Codnodo Studio - WhatsApp Business Platform

<div align="center">
  <img src="https://codnodo.com/logo.png](https://app.codnodo.com/" alt="Codnodo Studio Logo" width="200"/>
  
  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
  [![Node.js](https://img.shields.io/badge/node-%3E%3D%2016.0.0-brightgreen)](https://nodejs.org/)
  [![React](https://img.shields.io/badge/react-17.0.1-blue)](https://reactjs.org/)
  [![TypeScript](https://img.shields.io/badge/typescript-4.x-blue)](https://www.typescriptlang.org/)
</div>

## 📋 Sobre o Projeto

O **Codnodo Studio** é uma plataforma completa de atendimento via WhatsApp Business, desenvolvida para empresas que desejam otimizar seu atendimento ao cliente através de automação inteligente e gestão eficiente de conversas.

### ✨ Principais Funcionalidades

- 💬 **Multi-atendimento WhatsApp** - Gerencie múltiplas contas WhatsApp Business
- 🤖 **Chatbots Inteligentes** - Automação de respostas com IA
- 👥 **Gestão de Equipes** - Controle de acesso e permissões
- 📊 **Dashboard Analytics** - Relatórios detalhados de performance
- 🎯 **Campanhas de Marketing** - Envio em massa personalizado
- 📱 **Interface Responsiva** - Acesso via web, mobile e desktop
- 🔒 **Segurança Avançada** - Criptografia end-to-end
- 🌐 **Multi-idiomas** - Suporte a português, inglês e espanhol

## 🛠️ Tecnologias Utilizadas

### Backend
- **Node.js** - Runtime JavaScript
- **TypeScript** - Tipagem estática
- **Express.js** - Framework web
- **Sequelize** - ORM para banco de dados
- **Socket.io** - Comunicação em tempo real
- **JWT** - Autenticação segura
- **Multer** - Upload de arquivos

### Frontend
- **React** - Biblioteca de interface
- **Material-UI** - Componentes de design
- **Axios** - Cliente HTTP
- **Chart.js** - Gráficos e visualizações
- **i18next** - Internacionalização

### Banco de Dados
- **MySQL** - Banco principal
- **Redis** - Cache e sessões

## 🚀 Instalação e Configuração

### Pré-requisitos

- Node.js >= 16.0.0
- MySQL >= 8.0
- Redis >= 6.0
- Git

### 1. Clone o Repositório

```bash
git clone git@github.com:JhonasMartins/whatsticket-codnodo.git
cd whatsticket-codnodo
```

### 2. Configuração do Backend

```bash
cd backend
npm install
```

#### Configurar Variáveis de Ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` com suas configurações:

```env
# Database
DB_HOST=localhost
DB_USER=root
DB_PASS=sua_senha
DB_NAME=codnodo_db

# JWT
JWT_SECRET=seu_jwt_secret_super_seguro
JWT_REFRESH_SECRET=seu_refresh_secret

# Redis
REDIS_URI=redis://localhost:6379

# WhatsApp
WHATSAPP_SESSION_SECRET=sua_session_secret
```

#### Executar Migrações

```bash
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

#### Iniciar o Backend

```bash
npm run dev
```

### 3. Configuração do Frontend

```bash
cd ../frontend
npm install
```

#### Configurar Variáveis de Ambiente

```bash
cp .env.example .env
```

```env
REACT_APP_BACKEND_URL=http://localhost:8080
REACT_APP_HOURS_CLOSE_TICKETS_AUTO=24
```

#### Iniciar o Frontend

```bash
npm start
```

## 🐳 Docker (Opcional)

```bash
docker-compose up -d
```

## 📱 Uso da Plataforma

### Acesso Inicial

1. Acesse `http://localhost:3000`
2. Faça login com as credenciais padrão:
   - **Email:** admin@codnodo.com
   - **Senha:** 123456

### Configuração do WhatsApp

1. Vá para **Configurações > Conexões**
2. Clique em **Nova Conexão**
3. Escaneie o QR Code com seu WhatsApp Business
4. Aguarde a sincronização

### Criação de Chatbots

1. Acesse **Chatbots > Novo Bot**
2. Configure as mensagens automáticas
3. Defina os fluxos de conversa
4. Ative o bot na conexão desejada

## 📊 Estrutura do Projeto

```
codnodo-studio/
├── backend/                 # API e lógica de negócio
│   ├── src/
│   │   ├── controllers/     # Controladores da API
│   │   ├── models/          # Modelos do banco de dados
│   │   ├── services/        # Lógica de negócio
│   │   ├── routes/          # Rotas da API
│   │   └── utils/           # Utilitários
│   └── package.json
├── frontend/                # Interface do usuário
│   ├── src/
│   │   ├── components/      # Componentes React
│   │   ├── pages/           # Páginas da aplicação
│   │   ├── services/        # Serviços de API
│   │   └── utils/           # Utilitários
│   └── package.json
└── README.md
```

## 🔧 Scripts Disponíveis

### Backend
```bash
npm run dev          # Desenvolvimento com hot reload
npm run build        # Build para produção
npm start           # Iniciar em produção
npm run test        # Executar testes
```

### Frontend
```bash
npm start           # Servidor de desenvolvimento
npm run build       # Build para produção
npm test           # Executar testes
```

## 🤝 Contribuição

1. Faça um fork do projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 📞 Suporte

- **Email:** contato@codnodo.com
- **WhatsApp:** +55 11 9 3230-0536
- **Website:** [https://codnodo.com](https://codnodo.com)
- **Documentação:** [https://docs.codnodo.com](https://docs.codnodo.com)

## 🎯 Roadmap

- [ ] Integração com Instagram Direct
- [ ] Suporte a Telegram
- [ ] IA Avançada para respostas
- [ ] App Mobile nativo
- [ ] Integração com CRM
- [ ] API Webhooks

---

<div align="center">
  <p>Desenvolvido com ❤️ pela equipe <strong>Codnodo Studio</strong></p>
  <p>© 2025 Codnodo Studio. Todos os direitos reservados.</p>
</div>
