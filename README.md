# Lost & Found Platform
Website : - https://lostnfoundfrontend.onrender.com
A full-stack web application that helps users report, browse, and claim lost or found items. The platform simplifies the process of reconnecting people with their belongings through secure authentication, item management, and claim verification.

## Features

- User Registration & Login
- JWT Authentication
- Report Lost or Found Items
- Browse Available Items
- Item Details Page
- Submit Item Claims
- User Profile Management
- Admin Management
- Image Upload Support
- Email Notification Integration
- Responsive UI

---

## Tech Stack

### Frontend
- React.js
- Vite
- Axios
- GSAP
- Framer Motion
- Lucide React
- Font Awesome

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Multer
- Nodemailer
- CORS

---

## Project Structure

```
LostNFound
│
├── LostNFoundFrontEnd-main
│   ├── src
│   ├── components
│   ├── pages
│   └── assets
│
└── LostNFoundBackEnd-main
    ├── Controllers
    ├── Routes
    ├── Middleware
    ├── Models
    └── uploads
```

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
cd LostNFound
```

### Backend

```bash
cd LostNFoundBackEnd-main

npm install

npm start
```

### Frontend

```bash
cd LostNFoundFrontEnd-main

npm install

npm run dev
```

---

## Environment Variables

Create a `.env` file inside the backend folder.

Example:

```env
PORT=5000

MONGODB_URI=your_mongodb_connection

JWT_SECRET=your_secret_key

EMAIL=your_email

EMAIL_PASSWORD=your_email_password
```

---

## API Modules

- Authentication
- Lost & Found Item Management
- Claim Management
- Admin Operations

---

## Future Improvements

- Real-time notifications
- Search and advanced filters
- Location-based item discovery
- Chat between finder and owner
- Image similarity matching using AI
- Mobile application support

---

