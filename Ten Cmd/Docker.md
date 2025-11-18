## **1. `docker --version`**

Shows the installed Docker version.

`docker --version`

---

## **2. `docker pull`**

Downloads an image from Docker Hub (or another registry).

`docker pull ubuntu`

---

## **3. `docker images`**

Lists all Docker images stored on your machine.

`docker images`

---

## **4. `docker run`**

Creates and starts a container from an image.

`docker run ubuntu`

Common useful options:

`docker run -it ubuntu bash   # Interactive terminal docker run -d nginx          # Run in background (detached)`

---

## **5. `docker ps`**

Shows **running** containers.

`docker ps`

To see _all_ containers (including stopped):

`docker ps -a`

---

## **6. `docker stop`**

Stops a running container.

`docker stop <container-id>`

---

## **7. `docker start`**

Starts an existing (stopped) container.

`docker start <container-id>`

---

## **8. `docker rm`**

Deletes a container.

`docker rm <container-id>`

---

## **9. `docker rmi`**

Removes a Docker image.

`docker rmi ubuntu`

---

## **10. `docker logs`**

Shows output logs from a running container.

`docker logs <container-id>`

---
Below is a **complete, practical guide** to writing a **Dockerfile + Docker Compose** to run a **backend (BE)** and a **full-stack (FE + BE + DB)** setup.

I’ll show you **3 examples**:

1. ✔ **Backend (BE) only**
2. ✔ **Fullstack (Frontend + Backend)**
3. ✔ **Fullstack with database** (Node + React + PostgreSQL)

---

# ✅ **1. Backend Only – How to Write Build for BE**

Let’s assume your backend is **Node.js**.
### **📌 Project structure**

`backend/   package.json   server.js   Dockerfile   docker-compose.yml`

---

## **👉 Dockerfile for Backend**

`backend/Dockerfile`:

`FROM node:18  WORKDIR /app COPY package*.json ./ RUN npm install  COPY . . EXPOSE 5000  CMD ["npm", "start"]`

---

## **👉 docker-compose.yml (for backend only)**

```yaml
version: '3.9'

services:
  backend:
    build: ./backend
    container_name: backend_container
    ports:
      - "5000:5000"
    volumes:
      - ./backend:/app
    environment:
      - NODE_ENV=development

```

---

## **👉 Run it**

`docker compose up --build`

Your backend now runs inside Docker ✔

---

# 🟦 **2. Fullstack Setup: Backend + Frontend**

Assume:

- Frontend = React
    
- Backend = Node.js
    

### **📌 Project structure**

`frontend/ backend/ docker-compose.yml`

---

## **👉 Dockerfile for Frontend (React)**

`frontend/Dockerfile`:

`FROM node:18  WORKDIR /app COPY package*.json ./ RUN npm install  COPY . . EXPOSE 3000  CMD ["npm", "start"]`

---

## **👉 Dockerfile for Backend (Node.js)**

Same as before:

`backend/Dockerfile`:

```dockerfile
FROM node:18

WORKDIR /app
COPY package*.json ./
RUN npm install

COPY . .
EXPOSE 5000

CMD ["npm", "start"]

```

---

## **👉 docker-compose.yml (Frontend + Backend)**

```yml
version: '3.9'

services:
  frontend:
    build: ./frontend
    container_name: react_app
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
    environment:
      - CHOKIDAR_USEPOLLING=true
    depends_on:
      - backend

  backend:
    build: ./backend
    container_name: backend_app
    ports:
      - "5000:5000"
    volumes:
      - ./backend:/app

```
---

## **👉 Run fullstack**

`docker compose up --build`

- React → http://localhost:3000
- Backend → http://localhost:5000

Both run together 🔥

---

# 🟩 **3. Fullstack + Database (React + Node + PostgreSQL)**

### **📌 Project Structure**

`frontend/ backend/ docker-compose.yml`

---

## **👉 docker-compose.yml**

```yml
version: '3.9'

services:
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    volumes:
      - ./frontend:/app
    depends_on:
      - backend

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    volumes:
      - ./backend:/app
    environment:
      - DB_HOST=db
      - DB_USER=postgres
      - DB_PASSWORD=postgres
      - DB_NAME=mydb
    depends_on:
      - db

  db:
    image: postgres:15
    restart: always
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: mydb
    ports:
      - "5432:5432"
    volumes:
      - dbdata:/var/lib/postgresql/data

volumes:
  dbdata:

```

---

## **👉 Run it all**

`docker compose up --build`

Now you have:

- React on **3000**
- Node Backend on **5000**
- PostgreSQL database on **5432**

All working together 🎯

---

# 🎯 Want me to generate a full ready-to-run setup for YOUR project?

Tell me:
- Frontend framework (React / Angular / Vue?)
- Backend (Node / Django / Spring Boot?)
- Database (MySQL / PostgreSQL / MongoDB?)
- Port numbers?
I’ll generate a **complete Dockerfile + Docker Compose** tailored to your project.