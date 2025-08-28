# ARH Architecture Project

A full-stack architecture application with a Node.js backend and Flutter mobile app, featuring AR model viewing, chat functionality, and product management.

## 🏗️ Project Structure

```
├── arch_backend/          # Node.js + Express backend
│   ├── src/
│   │   ├── controllers/   # Business logic
│   │   ├── middleware/    # Authentication & validation
│   │   ├── models/        # Data models
│   │   ├── routes/        # API endpoints
│   │   ├── utils/         # Utility functions
│   │   └── config/        # Configuration files
│   ├── prisma/            # Database schema & migrations
│   └── server.js          # Main server file
├── arh_app/               # Flutter mobile application
│   ├── lib/
│   │   ├── screens/       # UI screens
│   │   ├── services/      # API & business logic
│   │   └── debug/         # Debug utilities
│   └── assets/            # Images, icons, 3D models
└── CONNECTION_GUIDE.md    # Network setup guide
```

## 🚀 Quick Start

### Prerequisites

- **Node.js 18+** and npm
- **Flutter SDK 3.8+**
- **MySQL 8.0+** database
- **Android Studio** or **Xcode** for mobile development

### 1. Backend Setup

```bash
cd arch_backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
# Edit .env with your database credentials

# Set up database
npm run db:migrate
npm run db:generate
npm run init-db

# Start the server
npm start
```

### 2. Flutter App Setup

```bash
cd arh_app

# Install dependencies
flutter pub get

# Run the app
flutter run
```

## 🔧 Configuration

### Backend Environment Variables

Create a `.env` file in `arch_backend/`:



### Database Setup

1. Install MySQL
2. Create database: `CREATE DATABASE arh_architecture;`
3. Run migrations: `npm run db:migrate`
4. Initialize with sample data: `npm run init-db`

