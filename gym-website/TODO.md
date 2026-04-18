# Gym Website MySQL Setup & Backend TODO

## Current Status: Starting...

### [ ] Step 1 Alt: Install MySQL 8.0 (No XAMPP)
1. Download: https://dev.mysql.com/downloads/installer/ → MySQL Installer Windows (web).
2. Run → **Developer Default**.
3. Root password: `Saisamarth*30`.
4. Install → Service created.
5. `services.msc` → MySQL80 → Start.

### Docker Alt (if Docker installed)
```
docker run -d --name mysql-gym -p 3306:3306 -e MYSQL_ROOT_PASSWORD=Saisamarth*30 mysql:8.0
```



### [ ] Step 2: Initialize Database
- In admin PowerShell: `mysql -u root -p` (Enter for blank pass).
- Inside MySQL: `source d:/gym-website/backend/config/schema.sql`
- Verify: `SHOW DATABASES; USE gym_website; SHOW TABLES;`
- Exit: `exit`

### [ ] Step 3: Configure backend/.env (if empty)
Edit d:/gym-website/backend/.env:
```
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=Saisamarth*30
DB_NAME=gym_website
PORT=5000
```

### [ ] Step 4: Install Backend Deps & Start Server
- New terminal: `cd backend`
- `npm install`
- `npm start`
- Expected logs: '✅ MySQL connected successfully', '🚀 Server running at http://localhost:5000'

### [ ] Step 5: Test Full Stack
- Backend health: Open http://localhost:5000/api/health
- Frontend: Open d:/gym-website/frontend/index.html (Live Server recommended)
- Admin login: admin@gymwebsite.com / Admin@123

### [ ] Step 6: All Done ✅
- Mark all complete.
- Optional: Set real root password: `mysql -u root`, `ALTER USER 'root'@'localhost' IDENTIFIED BY 'NewPass123!';`

**Notes**: If 'service not found', install MySQL8: https://dev.mysql.com/downloads/installer/

