
# Final Deployment Setup

This guide details the deployment orchestrations, container profile topographies, local environment verifications, and the production-ready startup pipelines required to run the integrated application ecosystem.

## 🐳 Container Architecture & Profiles

To isolate execution layers and guarantee portability across separate host systems, the infrastructure is completely containerized. The ecosystem operates two mutually exclusive runtime strategies using explicit Docker Compose profiles to match development and live deployment contexts.

```text
 ┌───────────────────────────────────────────────────────────────────────────┐
 │                               Docker Engine                               │
 ├───────────────────────────────────────────────────────────────────────────┤
 │  [Profile: infra]                                   [Profile: full]       │
 │  ┌────────────────   ┌──────────────┐   ┌──────────────┐   ┌───────────┐  │
 │  │ meal-db       │   │  meal-auth   │   │  meal-store  │   │ meal-api  │  │
 │  │ (PostgreSQL)  │   │  (Keycloak)  │   │   (MinIO)    │   │ (Backend) │  │
 │  └───────────────┘   └──────────────┘   └──────────────┘   └───────────┘  │
 └───────────────────────────────────────────────────────────────────────────┘

```

### Profile Topography

1. **Infrastructure Profile (--profile infra):** Launches solely the core storage engines and the identity gateway layer (PostgreSQL, Keycloak, and MinIO). This is the optimal configuration for active code iteration within development environments.
2. **Full Production Profile (--profile full):** Spins up the entire application mesh simultaneously. It compiles, packages, and deploys the production-ready application containers (Frontend, Backend API, DB, Keycloak, MinIO) in an end-to-end integrated ecosystem.

---

## 🏃‍♂️ Verification & Startup Sequence

Execute the following setup commands within the root workspace directories to launch and verify the runtime boundaries of the application:

### Option A: Complete Orchestration (Full Stack Mode)

Run everything—including ready-to-use frontend and backend builds—with a single execution string:

```bash
# Step 1: Initialize the entire integrated platform mesh in detached mode
docker compose --profile full up --build -d

# Step 2: Verify container running states and health boundaries
docker compose ps

```

#### Production Access Directory

Once the cluster boots successfully, the internal infrastructure services expose the following public network boundaries:

* **Frontend UI Gateway:** Available at [[http://localhost:3030](https://www.google.com/search?q=http://localhost:3030)](https://www.google.com/search?q=http://localhost:3030)
* **Backend REST API:** Exposed at [[http://localhost:8081](https://www.google.com/search?q=http://localhost:8081)](https://www.google.com/search?q=http://localhost:8081)
* **Keycloak Identity Server:** Listening at [[http://localhost:8080](https://www.google.com/search?q=http://localhost:8080)](https://www.google.com/search?q=http://localhost:8080)
* **PostgreSQL Database Instance:** Bound to localhost:5432

> **Default Test Account Matrix:**
> * **Application Login:** user / password
> * **Keycloak Management Console:** admin / admin
> 
> 

### Option B: Isolated Development Mode (IDE + Vite Engine)

If you are iteratively debugging code components locally while maintaining your infrastructure engines inside the Docker engine space:

```bash
# Step 1: Launch storage and security layers exclusively
docker compose --profile infra up -d

# Step 2: Boot backend service ('MealRecommendationApplication') via IDE

# Step 3: Switch to the frontend tree, install packages, and launch Vite
cd frontend
npm install
npm run dev

```

* Under development mode execution paths, the local client gateway is exposed at [[http://localhost:3000](https://www.google.com/search?q=http://localhost:3000)](https://www.google.com/search?q=http://localhost:3000).

---

## 🏗️ Monolithic Backend Manual Build Execution

If the target system requires a manual compilation of the Gradle multi-module layer without spinning up the integrated application container profile:

```bash
# Navigate to the backend environment root
cd backend

# Compile, run checks, and generate the standalone bootable JAR
./gradlew clean bootJar -x test

# Launch the compiled executable artifact manually
java -jar modules/03-application/build/libs/03-application-1.0-SNAPSHOT.jar

```

* **Note:** This workflow requires a valid target local configuration copy mapped to backend/modules/03-application/src/main/resources/application.yml before launching.

---

