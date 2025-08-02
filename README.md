# CivicTrack 🏛️

A full-stack civic issue reporting and tracking platform that empowers citizens to report and monitor local community issues like potholes, water leaks, garbage overflow, and more.

## 🚀 Features

- **Issue Reporting**: Report civic issues with photos, descriptions, and location
- **Real-time Tracking**: Monitor issue resolution status and updates
- **Community View**: See reports within a 3-5 km radius of your location
- **User Authentication**: Secure login/registration with JWT
- **Responsive Design**: Works seamlessly on mobile and desktop
- **Admin Dashboard**: Manage issues, users, and analytics (Phase 4)

## 🛠️ Tech Stack

### Backend
- **Node.js** + **Express.js** - Server framework
- **MongoDB** + **Mongoose** - Database and ODM
- **JWT** + **bcrypt** - Authentication and security
- **Multer** - File upload handling
- **Express Validator** - Input validation

### Frontend
- **React** + **Vite** - UI framework and build tool
- **Tailwind CSS** - Styling and responsive design
- **React Router** - Client-side routing
- **Axios** - HTTP client
- **React Hook Form** - Form handling
- **React Hot Toast** - Notifications

## 📁 Project Structure

```
CivicTrack/
├── backend/                 # Node.js + Express API
│   ├── models/             # MongoDB schemas
│   ├── routes/             # API endpoints
│   ├── middleware/         # Custom middleware
│   ├── utils/              # Utility functions
│   └── uploads/            # File uploads directory
├── frontend/               # React + Vite application
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/          # Page components
│   │   ├── utils/          # Utility functions
│   │   └── assets/         # Static assets
│   └── public/             # Public assets
└── docs/                   # Documentation
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

1. **Navigate to backend directory:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment setup:**
   ```bash
   cp env.example .env
   # Edit .env with your configuration
   ```

4. **Start development server:**
   ```bash
   npm run dev
   ```

   Backend will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start development server:**
   ```bash
   npm run dev
   ```

   Frontend will run on `http://localhost:3000`

## 📋 Development Phases

### ✅ Phase 1: Project Setup
- [x] Backend initialization (Node + Express + Mongoose)
- [x] Frontend setup (React + Vite + Tailwind)
- [x] Basic folder structure
- [x] ESLint + Prettier configuration

### 🔄 Phase 2: Backend Development
- [ ] User authentication (register, login, JWT)
- [ ] Issue model and CRUD operations
- [ ] File upload middleware
- [ ] API endpoints and validation
- [ ] Security and error handling

### ⏳ Phase 3: Frontend Development
- [ ] Component library (UI, forms, layout)
- [ ] Pages (login, dashboard, reporting)
- [ ] API integration
- [ ] Responsive design
- [ ] Authentication flow

### ⏳ Phase 4: Extra Features
- [ ] Map integration
- [ ] Admin dashboard
- [ ] Notifications
- [ ] Dark mode

### ⏳ Final Phase: Testing & Deployment
- [ ] Testing suite
- [ ] Production deployment
- [ ] Performance optimization

## 🔧 Environment Variables

### Backend (.env)
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/civictrack
JWT_SECRET=your-super-secret-jwt-key
JWT_EXPIRE=7d
MAX_FILE_SIZE=5242880
UPLOAD_PATH=./uploads
FRONTEND_URL=http://localhost:3000
```

## 📱 API Endpoints

### Health Check
- `GET /api/health` - API status

*More endpoints will be added in Phase 2*

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🏆 Hackathon Project

Built for [Hackathon Name] - Empowering communities through technology!

---

**Next Step**: Ready to proceed to Phase 2 - Backend Development! # CivicTrackk
