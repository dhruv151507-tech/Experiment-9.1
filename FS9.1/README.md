# React Docker App (Multi-Stage Build)

This project demonstrates how to build and run a React application using Docker with a multi-stage build process.

## 🚀 Steps

### 1️⃣ Build the Docker Image
```bash
docker build -t react-docker-app .
```

### 2️⃣ Run the Container
```bash
docker run -p 8080:80 react-docker-app
```

Then open your browser at [http://localhost:8080](http://localhost:8080)

---

This setup ensures minimal image size and efficient builds.
