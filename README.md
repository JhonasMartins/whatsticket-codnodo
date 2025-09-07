# 🚀 Codnodo Studio - WhatsApp Business Platform

<div align="center">
  <img src="https://codnodo.com/logo.png" alt="Codnodo Studio Logo" width="200"/>
  
  [![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
  [![Node.js](https://img.shields.io/badge/node-%3E%3D%2016.0.0-brightgreen)](https://nodejs.org/)
  [![React](https://img.shields.io/badge/react-17.0.1-blue)](https://reactjs.org/)
  [![TypeScript](https://img.shields.io/badge/typescript-4.x-blue)](https://www.typescriptlang.org/)
</div>

## 📋 About the Project

**Codnodo Studio** is a complete WhatsApp Business customer service platform, designed for companies that want to optimize their customer service through intelligent automation and efficient conversation management.

### ✨ Key Features

- 💬 **Multi-WhatsApp Support** - Manage multiple WhatsApp Business accounts
- 🤖 **Intelligent Chatbots** - AI-powered response automation
- 👥 **Team Management** - Access control and permissions
- 📊 **Analytics Dashboard** - Detailed performance reports
- 🎯 **Marketing Campaigns** - Personalized bulk messaging
- 📱 **Responsive Interface** - Access via web, mobile and desktop
- 🔒 **Advanced Security** - End-to-end encryption
- 🌐 **Multi-language** - Support for Portuguese, English and Spanish

## 🛠️ Technologies Used

### Backend
- **Node.js** - JavaScript runtime
- **TypeScript** - Static typing
- **Express.js** - Web framework
- **Sequelize** - Database ORM
- **Socket.io** - Real-time communication
- **JWT** - Secure authentication
- **Multer** - File upload handling

### Frontend
- **React** - UI library
- **Material-UI** - Design components
- **Axios** - HTTP client
- **Chart.js** - Charts and visualizations
- **i18next** - Internationalization

### Database
- **MySQL** - Primary database
- **Redis** - Cache and sessions

## 🚀 Installation and Setup

### Prerequisites

- Node.js >= 16.0.0
- MySQL >= 8.0
- Redis >= 6.0
- Git

### 1. Clone the Repository

```bash
git clone git@github.com:JhonasMartins/whatsticket-codnodo.git
cd whatsticket-codnodo
```

### 2. Backend Setup

```bash
cd backend
npm install
```

#### Configure Environment Variables

```bash
cp .env.example .env
```

Edit the `.env` file with your configurations:

```env
# Database
DB_HOST=localhost
DB_USER=root
DB_PASS=your_password
DB_NAME=codnodo_db

# JWT
JWT_SECRET=your_super_secure_jwt_secret
JWT_REFRESH_SECRET=your_refresh_secret

# Redis
REDIS_URI=redis://localhost:6379

# WhatsApp
WHATSAPP_SESSION_SECRET=your_session_secret
```

#### Run Migrations

```bash
npx sequelize-cli db:migrate
npx sequelize-cli db:seed:all
```

#### Start the Backend

```bash
npm run dev
```

### 3. Frontend Setup

```bash
cd ../frontend
npm install
```

#### Configure Environment Variables

```bash
cp .env.example .env
```

```env
REACT_APP_BACKEND_URL=http://localhost:8080
REACT_APP_HOURS_CLOSE_TICKETS_AUTO=24
```

#### Start the Frontend

```bash
npm start
```

## 🐳 Docker (Optional)

```bash
docker-compose up -d
```

## 📱 Platform Usage

### Initial Access

1. Access `http://localhost:3000`
2. Login with default credentials:
   - **Email:** admin@codnodo.com
   - **Password:** 123456

### WhatsApp Configuration

1. Go to **Settings > Connections**
2. Click **New Connection**
3. Scan the QR Code with your WhatsApp Business
4. Wait for synchronization

### Creating Chatbots

1. Access **Chatbots > New Bot**
2. Configure automatic messages
3. Define conversation flows
4. Activate the bot on the desired connection

## 📊 Project Structure

```
codnodo-studio/
├── backend/                 # API and business logic
│   ├── src/
│   │   ├── controllers/     # API controllers
│   │   ├── models/          # Database models
│   │   ├── services/        # Business logic
│   │   ├── routes/          # API routes
│   │   └── utils/           # Utilities
│   └── package.json
├── frontend/                # User interface
│   ├── src/
│   │   ├── components/      # React components
│   │   ├── pages/           # Application pages
│   │   ├── services/        # API services
│   │   └── utils/           # Utilities
│   └── package.json
└── README.md
```

## 🔧 Available Scripts

### Backend
```bash
npm run dev          # Development with hot reload
npm run build        # Production build
npm start           # Start in production
npm run test        # Run tests
```

### Frontend
```bash
npm start           # Development server
npm run build       # Production build
npm test           # Run tests
```

## 🤝 Contributing

1. Fork the project
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 📞 Support

- **Email:** contato@codnodo.com
- **WhatsApp:** +55 11 9 3230-0536
- **Website:** [https://codnodo.com](https://codnodo.com)
- **Documentation:** [https://docs.codnodo.com](https://docs.codnodo.com)

## 🎯 Roadmap

- [ ] Instagram Direct integration
- [ ] Telegram support
- [ ] Advanced AI for responses
- [ ] Native mobile app
- [ ] CRM integration
- [ ] Webhooks API

---

<div align="center">
  <p>Developed with ❤️ by the <strong>Codnodo Studio</strong> team</p>
  <p>© 2025 Codnodo Studio. All rights reserved.</p>
</div>
