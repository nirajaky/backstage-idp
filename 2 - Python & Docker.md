# Section 2: DevOps Application Notes

## 1. Introduction to DevOps

DevOps combines **Development (Dev)** and **Operations (Ops)** practices to automate and simplify the software development lifecycle.

Platform Engineering builds on DevOps foundations by providing reusable tools, infrastructure and automated workflows for developers.

In this section, we build a simple Python Flask API, containerize it using Docker and push the Docker image to a container registry.

### Project Workflow

1. Create a Python Flask API.
2. Install the required dependencies.
3. Create a GitHub repository.
4. Containerize the application using Docker.
5. Build and run the Docker image.
6. Push the image to a container registry.
7. Later, automate the process using CI/CD and deploy to Kubernetes.

---

## 2. Create a GitHub Repository

Create an empty repository on GitHub and connect your local project.

### Git Commands

```
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <repository-url>
git push -u origin main
```

**Explanation:**

- `git init` – Initializes a local Git repository.
- `git add .` – Stages all project files.
- `git commit` – Saves changes locally.
- `git remote add origin` – Connects the local repository to GitHub.
- `git push` – Uploads code to GitHub.

---

## 3. Install Docker

Docker is a containerization platform that packages an application along with its dependencies into a container.

Install Docker Desktop (Windows/Mac) or Docker Engine (Linux).

### Verify Docker Installation

```
docker --version
docker run hello-world
```

- `docker --version` – Checks the installed Docker version.
- `docker run hello-world` – Runs a test container to verify Docker is working.

---

## 4. Install Python and pip

Python is the programming language used to develop our API.

Pip is Python's package manager, used to install external libraries and dependencies.

### Verify Installation

```
python --version
python -m pip --version
```

On some systems, use `python3` instead of `python`.

---

## 5. Install Application Dependencies

Create a `requirements.txt` file to maintain the application's dependencies.

Example:

```
Flask
```

Install the dependencies:

```
python -m pip install -r requirements.txt
```

**Why requirements.txt?**

It helps maintain and install the same application dependencies across different environments.

---

## 6. Develop the Flask API

Flask is a lightweight Python web framework used to build REST APIs and web applications.

Install Flask:

```
python -m pip install Flask
```

### Example: app.py

```
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/")
def home():
    return jsonify({"message": "Hello from Flask API"})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

Run the application:

```
python app.py
```

Test the API:

```
curl http://localhost:5000/
```

Expected response:

```
{
    "message": "Hello from Flask API"
}
```

**Important:** The application listens on `0.0.0.0` so that it can accept connections from outside its container.

---

## 7. Create a Dockerfile

A Dockerfile contains instructions to build a Docker image for an application.

Create a file named `Dockerfile` in the project root directory.

### Example Dockerfile

```
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]
```

### Explanation

| Instruction | Purpose                                               |
| ----------- | ----------------------------------------------------- |
| `FROM`      | Defines the base image                                |
| `WORKDIR`   | Sets the working directory                            |
| `COPY`      | Copies files into the image                           |
| `RUN`       | Executes commands during image building               |
| `EXPOSE`    | Documents the application's container port            |
| `CMD`       | Defines the default command when the container starts |

---

## 8. Build and Run Docker Image

### Build Docker Image

```
docker build -t flask-api .
```

- `docker build` – Builds a Docker image.
- `-t flask-api` – Assigns a name to the image.
- `.` – Uses the current directory as the build context.

### Run Docker Container

```
docker run -d -p 5000:5000 --name flask-container flask-api
```

- `-d` – Runs the container in the background.
- `-p 5000:5000` – Maps host port 5000 to container port 5000.
- `--name` – Assigns a container name.

Test the application:

```
curl http://localhost:5000/
```

### Useful Docker Commands

```
docker images
docker ps
docker ps -a
docker logs flask-container
docker stop flask-container
docker start flask-container
docker rm flask-container
```

---

## 9. Push Docker Image to a Container Registry

A container registry is a storage location where Docker images are stored and distributed.

Examples:

- Docker Hub
- Amazon Elastic Container Registry (ECR)
- Azure Container Registry (ACR)
- Google Artifact Registry

### Step 1: Login to Registry

```
docker login
```

### Step 2: Tag the Image

```
docker tag flask-api <registry>/<namespace>/flask-api:v1
```

### Step 3: Push the Image

```
docker push <registry>/<namespace>/flask-api:v1
```

**Why do we need a container registry?**

Kubernetes clusters need access to container images to run applications. The registry stores these images so deployment systems can pull them when required.

---

## 10. End-to-End Workflow

The overall application workflow is:

```
Python Flask Application
          |
          v
      GitHub
          |
          v
      Dockerfile
          |
          v
    Docker Build
          |
          v
     Docker Image
          |
          v
 Container Registry
          |
          v
   Kubernetes (Next)
```

---

## 11. Key Concepts to Remember

| Technology         | Purpose                              |
| ------------------ | ------------------------------------ |
| Python             | Programming language                 |
| Flask              | Python web framework                 |
| Git                | Version control                      |
| GitHub             | Source code hosting                  |
| pip                | Python package manager               |
| Docker             | Containerization                     |
| Dockerfile         | Instructions to build an image       |
| Docker Image       | Packaged application                 |
| Docker Container   | Running instance of an image         |
| Container Registry | Stores and distributes images        |
| Kubernetes         | Container orchestration              |
| CI/CD              | Automates build, test and deployment |

### Final Takeaway

In this section, we learn how to develop a Python API, package it into a Docker container and push the resulting image to a container registry.

These are the foundational DevOps concepts required before moving towards CI/CD automation, Kubernetes, Argo CD and Platform Engineering.

Add the missing section-code stepClarify which commands are examples