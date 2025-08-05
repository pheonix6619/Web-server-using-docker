# Docker Web Server

A simple project to deploy a custom **Nginx web server** using Docker on Windows. The server serves a custom `index.html` page.

---

## Features
- Lightweight Nginx server  
- Custom HTML page  
- Run locally with Docker  

---

## Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running  
- Basic understanding of Docker commands  

---

## Project Structure
```
web-server-docker/
│
├── index.html          # Custom web page
├── Dockerfile          # Build custom Nginx image (optional)
└── README.md
```

---

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/pheonix6619/Web-server-using-docker.git
cd web-server-docker
```

---

### 2. Method 1: Run Using Volume Mount (No Custom Image)

This directly mounts your `index.html` into the Nginx container.

```powershell
docker run -d -p 8080:80 -v %cd%\index.html:/usr/share/nginx/html/index.html --name webserver nginx
```

Then open in browser: **http://localhost:8080**

---

### 3. Method 2: Build Custom Docker Image

#### Step 1: Build Image
```powershell
docker build -t mynginx .
```

#### Step 2: Run Container
```powershell
docker run -d -p 8080:80 --name webserver mynginx
```

Then open in browser: **http://localhost:8080**

---

## Managing Containers

Stop container:
```powershell
docker stop webserver
```

Remove container:
```powershell
docker rm webserver
```

Check logs:
```powershell
docker logs webserver
```

---

## Troubleshooting

- **Port already in use (8080 error):**  
  Use another port (e.g., `-p 8081:80`) or free port 8080:  
  ```powershell
  netstat -ano | findstr :8080
  taskkill /PID <PID> /F
  ```

- **Container name conflict:**  
  Remove old container:  
  ```powershell
  docker rm customweb
  ```

---

## License
This project is for educational purposes.
