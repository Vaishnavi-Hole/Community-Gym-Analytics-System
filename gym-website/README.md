# 🏋️ 2N sport & fintness - Gym Website

Production-ready gym website with Node.js backend, MySQL database, ML service (Flask), and modern HTML/CSS/JS frontend.

---

## 📁 Project Structure

```
gym-website/
├── frontend/           ← Static frontend (served by backend)
│   ├── index.html      ← Main homepage
│   ├── admin.html      ← Admin dashboard
│   ├── css/
│   │   ├── style.css   ← Main stylesheet
│   │   └── admin.css   ← Admin styles
│   └── js/
│       ├── api.js      ← API client
│       ├── main.js     ← Homepage logic
│       └── admin.js    ← Admin dashboard logic
│
├── backend/            ← Express API (Node.js)
│   ├── server.js
│   ├── config/
│   │   ├── db.js       ← MySQL connection pool
│   │   └── schema.sql  ← Database schema + seed data
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   │   └── auth.js     ← JWT protect + adminOnly
│   ├── uploads/        ← Uploaded gym images
│   ├── .env            ← Environment variables
│   └── package.json
│
├── database/           ← Database files
│   └── schema.sql      ← Main database schema
│
└── ml-service/         ← Flask ML API (Python)
    ├── flask_app.py
    ├── gym_dataset.csv
    └── requirements.txt
```

---

## ⚡ Quick Start (Local)

### Prerequisites
- Node.js (v16+)
- MySQL Server (v8+)
- Python 3.10+ (for ML service, optional)

### 1. Database Setup
```bash
# Start MySQL and create database
mysql -u root -p
```
```sql
CREATE DATABASE IF NOT EXISTS gym_website;
USE gym_website;
SOURCE database/schema.sql;
EXIT;
```

### 2. Backend Setup
```bash
cd backend
npm install
# Edit .env file with your MySQL credentials (DB_PASSWORD, JWT_SECRET)
npm start
# Server runs on http://localhost:5000
```

### 3. ML Service (Optional)
```bash
cd ml-service
pip install -r requirements.txt
python flask_app.py
# Runs on http://localhost:5001
```

### 4. Access the Website
- Open http://localhost:5000 in your browser
- Frontend is served by the backend

---

## 🔑 Default Admin Login
```
Email:    admin@gym.com
Password: Admin@123 (change immediately after login)
```
> ⚠️ The password is pre-hashed in the database. Change it via the admin panel after first login.

---

## 🌐 Deployment

### Backend → Render / Heroku
1. Push code to GitHub
2. Create a new web service
3. Set root directory to `backend/`
4. Build command: `npm install`
5. Start command: `npm start`
6. Add environment variables: `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `JWT_SECRET`, `PORT`

### Frontend → Netlify / Vercel
1. Deploy the `frontend/` folder
2. Update `API_BASE` in `frontend/js/api.js` to your backend URL
3. Update `ML_BASE` to your ML service URL (if deployed)

### ML Service → Render (Free)
1. Create a web service
2. Root directory: `ml-service/`
3. Build: `pip install -r requirements.txt`
4. Start: `gunicorn flask_app:app`
5. Update `ML_BASE` in `frontend/js/api.js`

### Database → PlanetScale / Railway / AWS RDS
- Export schema from `database/schema.sql`
- Import to cloud MySQL
- Update backend environment variables

---

## 🔒 Security Features
- bcrypt password hashing (rounds = 10)
- JWT authentication with 7-day expiry
- Role-based access (user/admin)
- CORS enabled for frontend
- File upload validation (images only, 5MB max)
- SQL injection protection via parameterized queries

---

## 🤖 ML API Endpoints
```
POST /api/bmi        { weight, height } → BMI calculation
POST /api/recommend  { weight, height, age, sex, fitness_goal, hypertension, diabetes } → Personalized fitness plan
GET  /api/fitness-goals → Available goals
GET  /health → Health check
```

## 📡 Backend API Endpoints
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me               (protected)

GET    /api/reviews
POST   /api/reviews               (user)
DELETE /api/reviews/:id           (admin)

POST   /api/enquiries
GET    /api/enquiries             (admin)
DELETE /api/enquiries/:id         (admin)

GET    /api/images
POST   /api/images                (admin, multipart)
DELETE /api/images/:id            (admin)

GET    /api/timings
PUT    /api/timings/:day          (admin)

GET    /api/admin/users           (admin)
DELETE /api/admin/users/:id       (admin)

GET    /api/health → Health check
```

---

## 🛠️ Technologies Used
- **Backend**: Node.js, Express.js, MySQL2, bcryptjs, jsonwebtoken, multer, cors
- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **ML Service**: Python, Flask, Pandas, scikit-learn
- **Database**: MySQL
- **Deployment**: Render (backend/ML), Netlify (frontend)

---

## 📝 Notes
- Admin dashboard shows real-time counts for users, enquiries, reviews, and images.
- Image uploads are stored in `backend/uploads/`.
- ML service provides BMI calculation and fitness recommendations based on user data.
- All passwords are hashed; reset via database if needed.
