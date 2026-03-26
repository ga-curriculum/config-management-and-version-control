# Configuration Management and Version Control

**Session Time:** 120 minutes

---

## Table of Contents
1. The Purpose of Configuration Management in AI
2. Version Control for System Configurations
3. Automation Tools and Operational Risk
4. Lab Reference: Environment Setup Walkthrough
5. Wrap-Up and Reflection
6. Resources

---

## Module Overview

Discover how infrastructure-as-code and version control tools ensure consistency and traceability in AI environments. Learn to automate setup, manage dependencies, and roll back safely. Transitioning models through the machine learning workflow stages—specifically moving from "Model Selection & Training" to "Deployment & Monitoring"—often exposes hidden system dependencies. Proper configuration management mitigates these risks.

---

## Session Breakdown

| Segment | Topic                                         | Duration (minutes) |
|---------|-----------------------------------------------|--------------------|
| 1       | Module Overview                               | 10                 |
| 2       | The Purpose of Configuration Management in AI | 20                 |
| 3       | Version Control for System Configurations     | 10                 |
| 4       | Automation Tools and Operational Risk         | 20                 |
| 5       | Lab: Environment Setup Walkthrough            | 60                 |
| 6       | Wrap-Up and Reflection                        | 5                  |

---

## 1. The Purpose of Configuration Management in AI

**Learning Objective:** Define the purpose of configuration management in AI operations.

In AI and machine learning projects, ***environmental drift*** is a major cause of deployment bottlenecks, making moving from a prototype to production incredibly challenging. 

>An AI model is highly sensitive to the environment it runs in—down to the specific minor versions of OS packages, GPU drivers (like NVIDIA CUDA), and Python libraries (e.g., PyTorch, Pandas). 

Configuration management is the practice of systematically handling these dependencies so that environments are declarative, consistent, and perfectly reproducible. 

> Without configuration management, you run into the classic "**it works on my machine**" syndrome, creating friction when handing off a model from a data scientist to an ML engineer.


![Why Docker](https://accesto.com/blog/static/b4950fbfb56324ada87c9064046769b1/29007/docker-explained-5.png)
<sub>[Image Source](https://accesto.com/blog/what-is-docker-and-why-to-use-it/)</sub>


### Short Intro to Docker

Transitioning models from the local development environment into the **Deployment & Monitoring** phase requires strict environmental control to prevent dependency clashes. 

> A `Dockerfile` acts as the blueprint for this configuration management, defining exactly how to build a reproducible machine learning environment.
>

#### Dockerfile Lifecycle and Structure

A `Dockerfile` takes your code, dependencies, and environment variables and packages them into a portable, read-only "Image." That image can then be instantiated as a "Container" anywhere—a local laptop, a testing server, or a production cloud cluster—guaranteeing consistent execution.
<br/><br/>

```mermaid
graph LR
    %% Define styles
    classDef input fill:#f9f0ff,stroke:#722ed1,stroke-width:2px,color:#000;
    classDef engine fill:#fffbe6,stroke:#ffe58f,stroke-width:2px,color:#000;
    classDef artifact fill:#e6f7ff,stroke:#1890ff,stroke-width:2px,color:#000;
    classDef runtime fill:#f6ffed,stroke:#52c41a,stroke-width:2px,color:#000;

    %% Nodes
    Code[AI Source Code<br/><i>inference.py, model.pkl</i>]:::input
    Blueprint[Dockerfile<br/><i>Environment Blueprint</i>]:::input
    Build((Docker Engine)):::engine
    Image[(Docker Image<br/><i>Read-Only Package</i>)]:::artifact
    Registry[(Container Registry<br/><i>Docker Hub / AWS ECR</i>)]:::artifact
    Container1[Local Container<br/><i>Testing Environment</i>]:::runtime
    Container2[Production Container<br/><i>Cloud K8s Cluster</i>]:::runtime

    %% Flow connections
    Code --> Build
    Blueprint --> Build
    Build -->|docker build| Image
    
    Image -->|docker push| Registry
    Registry -.->|docker pull| Container2
    
    Image -->|docker run| Container1
    Image -->|docker run| Container2
```

<br/><br/>

### Practical Use Case: Building an ML Inference API

Below is a practical snippet of a production-ready **Dockerfile** for an AI application.

```dockerfile
# 1. Use a lightweight Python base image
FROM python:3.9-slim

# 2. Set environment variables to optimize Python for containerization
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 3. Set the working directory
WORKDIR /app

# 4. Copy ONLY requirements first to leverage Docker layer caching
COPY requirements.txt .

# 5. Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# 6. Copy the rest of the application code and model artifacts
COPY . .

# 7. Expose the port the app runs on
EXPOSE 8000

# 8. Define the command to run the API
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]

```

### Detailed Structure Explanation

#### The Dockerfile Structure (Layering)

A `Dockerfile` is simply a text document containing all the commands a user could call on the command line to assemble an image. Docker builds images by reading these instructions from top to bottom. Each instruction creates a new "layer" over the previous one, which is highly beneficial for build caching.

```mermaid
graph TD
    %% Define styles
    classDef file fill:#f9f0ff,stroke:#722ed1,stroke-width:2px,color:#000;
    classDef action fill:#fafafa,stroke:#d9d9d9,stroke-width:1px,color:#333;

    subgraph The_Dockerfile [Dockerfile Sequential Execution]
        direction TB
        
        L1([1. FROM]):::file -->|Pulls Base ML Image OS| R1[python:3.9-slim]:::action
        L2([2. WORKDIR]):::file -->|Sets Execution Context| R2[app]:::action
        L3([3. COPY]):::file -->|Transfers Dependency List| R3[requirements.txt]:::action
        L4([4. RUN]):::file -->|Executes OS/Python Builds| R4[pip install -r requirements.txt]:::action
        L5([5. COPY]):::file -->|Transfers Application Code| R5[. .]:::action
        L6([6. CMD]):::file -->|Defines Container Startup| R6[uvicorn main:app]:::action
        
        L1 --> L2 --> L3 --> L4 --> L5 --> L6
    end
```

1. **`FROM` (The Foundation):** Every Dockerfile must start with a `FROM` instruction. For AI workloads, this is usually a heavy base image containing the OS and necessary runtimes (e.g., `python:3.9-slim` or `nvidia/cuda:11.8.0-cudnn8-runtime-ubuntu22.04`).
2. **`WORKDIR` (The Workspace):** Sets the working directory inside the container. All subsequent `COPY`, `RUN`, and `CMD` instructions execute relative to this path.
3. **`COPY` (Data Ingestion):** Moves files from your local host machine (like your inference scripts and trained model weights) into the container's filesystem.
4. **`RUN` (The Builder):** Executes commands in a new layer on top of the current image and commits the results. This is primarily used for installing OS-level dependencies (`apt-get install`) and Python packages (`pip install`).
5. **`CMD` / `ENTRYPOINT` (The Engine):** Specifies the default command that executes when the container *starts* (not when it builds). For an AI model, this is typically launching the web server (like FastAPI or Flask) to serve predictions.


### Practical Example: Dependency Clashes
<br/><br/>
Imagine a text classification model built and trained using `scikit-learn` version 1.0 on a developer's laptop. The production server, however, has `scikit-learn` version 1.2 installed globally. 

When the model is deployed, an unexpected deprecated function causes the inference API to crash. 

By using configuration management tools like *Docker*, the exact environment (including Python 3.9 and `scikit-learn` 1.0) is encapsulated in an image, ensuring the production environment is an identical clone of the development environment.

---

## 2. Version Control for System Configurations

**Learning Objective:** Apply version control to track and manage changes to system configurations.

Software engineers use version control (like Git) to track application code. In AI Systems Engineering, you must apply the exact same discipline to your infrastructure and configuration files. Tracking a `Dockerfile`, `requirements.txt`, or `docker-compose.yml` in GitHub allows your team to maintain a historical audit trail of *why* an environment changed, *who* changed it, and *when*.

When configuration is treated as code, you can use pull requests to peer-review environment changes before they impact the production system, ensuring stability across the deployment lifecycle.

```mermaid
gitGraph
    commit id: "Initial setup"
    branch feature/update-cuda-drivers
    checkout feature/update-cuda-drivers
    commit id: "Update Dockerfile to CUDA v11.8"
    commit id: "Pin PyTorch to v2.0.1"
    checkout main
    merge feature/update-cuda-drivers id: "Merge environment update"
    commit id: "Deploy new config to Prod"
    commit id: "Incident Detected" type: HIGHLIGHT
    commit id: "Revert 'Merge environment update'" type: REVERSE
    commit id: "Deploy stable config to Prod"

```

Accidentally committing a database password or API key to a public GitHub repository is a painful security risk. 

### The `.env` File Pattern

The `.env` (dotenv) pattern is a standard approach to managing environment variables. An `.env` file is a simple text file containing key-value pairs that define configuration settings and secrets.

* **Security:** You explicitly add `.env` to your `.gitignore` file so it is never tracked by version control.
* **Portability:** It allows you to seamlessly switch an AI application between development, staging, and production environments simply by swapping out the `.env` file on the host machine.

**Practical Use Case in AI:**
Your local development environment needs to connect to a local mock database, but production needs to connect to a managed AWS RDS instance.

```env
# Example .env file
MODEL_VERSION=v2.1
DATABASE_URL=postgres://user:password@localhost:5432/feature_store
OPENAI_API_KEY=sk-xxxx...

```

### Practical Example: The Rollback

A new version of a feature store configuration is merged and deployed on a Friday afternoon. Within an hour, latency spikes, and the model serving endpoint begins timing out. Because the configuration was version-controlled in GitHub, the operations team can instantly run `git revert`, rolling back the `docker.yml` file to the last known stable state and restoring service in minutes while the root cause is investigated.

---

## 3. Automation Tools and Operational Risk

**Learning Objective:** Assess how automation tools improve reliability and reduce operational risk.

Manual server configuration leads to "**snowflake servers**"—unique, fragile environments that are impossible to accurately reproduce if a disaster occurs. Automation tools eliminate human error from the deployment process, directly addressing common challenges in ML projects.

By defining multi-container environments declaratively (e.g., using Docker Compose), teams can spin up complex architectures consisting of databases, caching layers, and AI inference APIs with a single command. This standardization massively reduces operational risk by ensuring the deployment process is identical every single time.

> Managing complex, multi-container AI systems requires strict configuration management and orchestration.

### Docker Compose Explained

While a `Dockerfile` builds a single image, **Docker Compose** is a tool for defining and running multi-container applications. You configure your application's services, networks, and volumes in a single declarative YAML file (`docker-compose.yml`).

**Practical Use Case in AI:**
An operational AI system is rarely just a single container. A recommendation system might require a Python FastAPI server hosting the model, a Redis cache for rapid feature retrieval, and a PostgreSQL database for logging predictions. Docker Compose allows you to spin up this entire architecture with a single command, building confidence in managing isolated configurations efficiently.

```mermaid
graph TD
    classDef yaml fill:#f9f0ff,stroke:#722ed1,stroke-width:2px,color:#000;
    classDef container fill:#f6ffed,stroke:#52c41a,stroke-width:2px,color:#000;

    Compose[docker-compose.yml]:::yaml -->|docker compose up| Network
    
    subgraph Network [Isolated Docker Network]
        API[ML Inference API Container]:::container
        Cache[Redis Cache Container]:::container
        DB[PostgreSQL Container]:::container
        
        API <--> Cache
        API <--> DB
    end

```

### Essential Docker Compose Commands

A simple `docker-compose.yml` file

```yaml
services:
  model_api:
    image: my-ml-api:1.0
    ports:
      - "8000:8000"
    environment:
      - MODEL_VERSION=v2
  redis_cache:
    image: redis:alpine
    ports:
      - "6379:6379"

```

Once your `docker-compose.yml` is running (usually started via `docker compose up -d`), you manage the lifecycle of the system using the following commands:

* **`docker compose ps` (Process Status):** Lists all containers defined in your compose file and shows their current state (e.g., `Up`, `Exited`, `Restarting`) and mapped ports. Useful for quickly checking if your AI serving endpoint crashed.
* **`docker compose logs`:** Outputs the aggregated console logs from *all* services running in the compose environment.
* *Pro-tip:* Use `docker compose logs -f` to "follow" the log stream live, or `docker compose logs api_service` to isolate logs from just the ML model container during an incident investigation.


* **`docker compose down`:** The clean-up command. It gracefully stops all running containers, removes them, and tears down the isolated internal network created by `up`. This leaves your host machine exactly as it was before you started.


**Practical Example: Multi-Service Orchestration**


An AI recommendation system requires three interconnected services: a Python FastAPI server hosting the model, a Redis cache for rapid feature retrieval, and a PostgreSQL database for logging predictions. Instead of manually installing and linking these on a host machine, an engineer writes a `docker-compose.yml` file. By simply running `docker-compose up`, all three services are automatically downloaded, built, networked together, and launched in isolated containers.

---

## 4. Lab Reference: Environment Setup Walkthrough

**Lab Objective:** Use Docker Compose to run multiple environments locally for development, testing, and production. This lab builds confidence in managing isolated configurations efficiently.

> [!NOTE]
>
> [Lab: Environment Setup Walkthrough](https://git.generalassemb.ly/ai-systems-engineering-reliability/lab-3-environment-setup-walkthrough)
> 
> **Note**: Please refer to the dedicated [Lab Guide](https://git.generalassemb.ly/ai-systems-engineering-reliability/lab-3-environment-setup-walkthrough)
 for full instructions, architectural constraints, and deliverables.


**Required Tools:**

* Docker Desktop (free)
* Docker Compose
* GitHub

---

## 5. Wrap-Up and Reflection

**Reflection Questions:**

1. Think about a time when a software or model deployment failed due to an environmental mismatch. How would containerization have mitigated that issue?
2. Why is it dangerous to manually SSH into a production server to install a missing Python package, even if it fixes an immediate outage?

---

## 6. Resources

* [Docker Overview & Architecture](https://docs.docker.com/get-started/overview/)
* [Docker Compose Documentation](https://docs.docker.com/compose/)
* [Trunk-based development](https://www.atlassian.com/continuous-delivery/continuous-integration/trunk-based-development)
* [Git Branching Strategies](https://www.atlassian.com/git/tutorials/comparing-workflows)
