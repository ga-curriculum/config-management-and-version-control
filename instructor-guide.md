# Instructor Guide: Configuration Management and Version Control

## Module Overview
In this module, students discover how infrastructure-as-code and version control tools ensure consistency and traceability in AI environments. Transitioning models through the machine learning workflow stages—specifically moving from "Model Selection & Training" to "Deployment & Monitoring"—often exposes hidden system dependencies. This session teaches learners how to automate setup, manage dependencies, and roll back safely to prevent deployment bottlenecks.

## Learning Objectives
By the end of this session, students will be able to:
* Define the purpose of configuration management in AI operations.
* Apply version control to track and manage changes to system configurations.
* Assess how automation tools improve reliability and reduce operational risk.

## Session Pacing Guide (120 Minutes total)

| Duration   | Segment                                       | Instructor Action                                                                                                                                    |
|:-----------|:----------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------|
| **10 min** | **Module Overview & Introduction**            | Frame the problem: Ask the class how many times they've heard or said, "It works on my machine!" when dealing with ML models.                        |
| **20 min** | **The Purpose of Configuration Management**   | Explain environmental drift. Draw or display the difference between Virtual Machines and Containers.                                                 |
| **10 min** | **Version Control for System Configurations** | Discuss treating infrastructure as code. Show a Git branching strategy specifically tailored for environment updates (e.g., updating a CUDA driver). |
| **20 min** | **Automation Tools and Operational Risk**     | Live demo of `docker-compose up`. Show multiple services (e.g., a web API, a Redis cache) starting simultaneously.                                   |
| **60 min** | **Lab: Environment Setup Walkthrough**        | Facilitate the lab. Help students install Docker Desktop if they haven't already. Troubleshoot port conflicts.                                       |
| **5 min**  | **Wrap-Up & Reflection**                      | Lead a brief discussion on why manual server intervention is a major operational risk.                                                               |

---

## Delivery Notes & Teaching Tips

### 1. The Purpose of Configuration Management in AI
* **The "Snowflake Server" Analogy:** Students usually understand technical debt. Explain that a manually configured server is a "snowflake"—unique, beautiful, but fragile and impossible to replicate exactly once it melts.
* **Tie Back to the ML Workflow:** Remind them that moving from a prototype to production is a common bottleneck. Configuration management directly addresses the "Deployment Bottlenecks" challenge mentioned in earlier modules.
* **Visual Aid:** Use diagrams to show how a Docker container packages the application code, the Python runtime, and the system libraries (like CUDA) all together, isolating it from the host OS. 

### 2. Version Control for System Configurations
* **Concept Check:** Ensure they understand that Git isn't just for Python or Java code; it's for `requirements.txt`, `Dockerfile`, and `docker-compose.yml`.
* **The Audit Trail:** Emphasize the security and compliance angle. If an AI system starts making biased or erroneous predictions, version control allows the team to pinpoint exactly when the environment or model weights were changed.

### 3. Automation Tools and Operational Risk
* **Live Demo over Slides:** Do not just show a slide of a Docker Compose file. Open a terminal and run `docker-compose up` live. 
* **Show the Code:** Briefly show a simple `docker-compose.yml` to demystify it. Focus on how declarative it is—you state *what* you want, not *how* to build it step-by-step.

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

---

## Lab Guide: Environment Setup Walkthrough

**Lab Objective:** Use Docker Compose to run multiple environments locally for development, testing, and production. This lab builds confidence in managing isolated configurations efficiently.

### Setup

* Ensure all students have Docker Desktop installed and running.
* Ensure students have cloned the starter repository from GitHub.

### Common Student Issues & Solutions

| *Issue*                              | *Solution*                                                                                                                                                                                                                |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Port 8000 is already in use.         | This is a classic local development issue. Show them how to find the conflicting process or simply change the host port mapping in their `docker-compose.yml` (e.g., `"8080:8000"`).                                      |
| Docker image builds taking too long. | If the Wi-Fi is slow, have them use pre-built images from Docker Hub rather than building complex ML images from scratch during the lab.                                                                                  |
| AI Hallucinations for Docker syntax. | If the AI gives a complex or weird answer for a Docker Compose configuration, teach students to cross-reference. "Ask the AI: *'Are you sure? Can you verify that against the official Docker Compose v3 specification?'* |



### Debrief Questions

At the end of the lab, ask:

1. "If you wanted to add a PostgreSQL database to your local setup, how many lines of code would you need to add to your Docker Compose file?"
2. "How does this approach change the way you would onboard a new data scientist to your team?"

---

## Resources for the Instructor

* **Reference:** 
  * [Docker Best Practices for Python Developers](https://docs.docker.com/language/python/)
  * [The Twelve-Factor App (Config Section)](https://12factor.net/config)
* **AI Prompt Bank:** Keep these handy to share with students who are stuck:
  * *"I'm getting an 'exec format error' when running my Docker container. What does this mean and how do I fix it for an ARM-based Mac?"*
  * *"Write a Dockerfile for a Python 3.9 FastAPI application that installs dependencies from a requirements.txt file and exposes port 80."*
