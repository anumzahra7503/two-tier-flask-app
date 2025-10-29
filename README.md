# Two-Tier Flask Application (Flask + MySQL + Docker)

## Overview
This project is a two-tier web application built using Flask (Python) for the web server and MySQL for the database.  
The entire setup is containerized using Docker, allowing easy deployment and scalability.

---

## Architecture

Client (Browser)
↓
Flask Application (Container)
↓
MySQL Database (Container)


- The Flask container runs the web app and communicates with the database.
- The MySQL container stores submitted messages.
- Containers are networked using Docker.

---

## Docker Setup

### Step 1: Build the Flask App Image
```bash
docker build -t flaskapp .
Step 2: Run the MySQL Container
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=flaskdb \
  mysql:5.7

Step 3: Run the Flask Container
docker run -d \
  -p 5000:5000 \
  --name flask-app \
  --link mysql-db:mysql \
  -e MYSQL_HOST=mysql \
  -e MYSQL_USER=root \
  -e MYSQL_PASSWORD=root \
  -e MYSQL_DB=flaskdb \
  flaskapp

Access the Application
Once both containers are running, open your browser and go to:
http://<your-server-ip>:5000


Or, if running locally:

http://localhost:5000

Using Docker Compose
You can start the entire application stack with a single command:

docker-compose up -d
Testing
Open the web app in your browser.
Submit a message using the input form.

The message will be stored in the MySQL database and displayed on the page.

Project Structure
two-tier-flask-app/
│
├── app.py
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── templates/
│   └── index.html
├── message.sql
└── README.md

Future Enhancements

Add CI/CD pipeline using Jenkins or GitHub Actions
Deploy to AWS ECS or EKS
Add user authentication
Use an ORM such as SQLAlchemy

Author:
Developed by Anum Zahra


---

### Step 3: Commit and push to GitHub

Once the file is saved, run these commands:

```bash
git add README.md
git commit -m "Added README.md"
git push origin main
