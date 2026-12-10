# Node.js CI/CD Demo App

A sample Node.js (Express) web app with an automated CI/CD pipeline built using **GitHub Actions** and **Docker**. Every push to the `main` branch automatically tests the code, builds a Docker image, and pushes it to **DockerHub**.

## Pipeline Flow

```
git push (main) → Test (Jest) → Build Docker image → Push to DockerHub
```

| Job | What it does |
|-----|--------------|
| `test` | Sets up Node.js 22, installs dependencies with `npm ci`, runs Jest tests |
| `build-and-push` | Runs only if tests pass; logs in to DockerHub, builds the image, pushes `jaza1242/nodejs-demo-app:latest` |

The workflow is defined in [`.github/workflows/main.yml`](.github/workflows/main.yml).

## Project Structure

```
nodejs-demo-app/
├── .github/workflows/main.yml   # CI/CD pipeline
├── app.js                       # Express app
├── server.js                    # Starts the server on port 3000
├── app.test.js                  # Jest + Supertest test
├── Dockerfile                   # Image definition (node:22-alpine)
├── .dockerignore
├── .gitignore
└── package.json
```

## Secrets Used

Configured in **Settings → Secrets and variables → Actions**:

- `DOCKERHUB_USERNAME`: DockerHub username
- `DOCKERHUB_TOKEN`: DockerHub access token (Read & Write)

## Run Locally

```bash
npm install
npm test
npm start
```

Open http://localhost:3000

## Run the Docker Image

```bash
docker run -p 3000:3000 jaza1242/nodejs-demo-app:latest
# or with Podman
podman run -p 3000:3000 docker.io/jaza1242/nodejs-demo-app:latest
```

Open http://localhost:3000 and you'll see `Hello from CI/CD Pipeline!`

## Results

### GitHub Actions runs

The latest runs pass both jobs. The earlier failed runs were fixed by correcting the Dockerfile (Node version and a case-sensitive `package*.json` filename).

![GitHub Actions runs](screenshots/github-actions-runs.png)

### App running from the DockerHub image

![App output](screenshots/app-output.png)

## Tools Used

Node.js, Express, Jest, Supertest, Docker, GitHub Actions, DockerHub, Podman
