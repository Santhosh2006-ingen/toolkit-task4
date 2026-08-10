# Internship Final Retrospective - Week 4

## 1. Executive Summary
Over the past 4 weeks as a Junior Software Engineer Intern, I successfully designed, containerised, and integrated a complete microservices stack combining FastAPI, Docker, GitHub Actions CI/CD, and ROS 2 middleware concepts[cite: 1].

## 2. Key Accomplishments
- **Week 1:** Set up repository structures (`santhosh-toolkit`) with Ruff, Black, Mypy, and built initial FastAPI CRUD endpoints[cite: 1].
- **Week 2:** Implemented JWT-based Authentication, Role-Based Access Control (RBAC), and database schema migrations using Alembic[cite: 1].
- **Week 3:** Containerised backend services using multi-stage Dockerfiles, set up Docker Compose, configured GitHub Actions CI/CD pipeline, and wrote ROS 2 Pub/Sub nodes[cite: 1].
- **Week 4:** Integrated the frontend dashboard (`fleet-console-lite`) connecting REST endpoints with simulated telemetry feeds[cite: 1].

## 3. Challenges & Lessons Learned
- **Docker API Connections:** Encountered initial daemon connection issues on local Windows environment, which was resolved by ensuring Docker Desktop engine was active before invoking `docker-compose`.
- **Environment Pathing:** Resolved PowerShell module execution paths by executing packages via python module execution (`python -m uvicorn`).

## 4. Future Improvements
- Implement a full WebSockets bridge using `rosbridge_suite` to stream live ROS 2 telemetry directly into the React dashboard[cite: 1].
- Increase test coverage above 85% using `pytest-cov`[cite: 1].