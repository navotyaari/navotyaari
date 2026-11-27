---
# Navot Yaari

Software Engineer with experience building production systems in Python and C++. At Prisma Photonics, I worked on a high-throughput, real-time optical sensing platform, with responsibility for its on-premise software pipeline, including Python services, C++/CUDA components, deployment automation, and system monitoring.

M.Sc. in Mathematics (Summa Cum Laude), Tel Aviv University.

## Interests

- Systems and infrastructure software
- Backend services and distributed systems
- Software architecture and performance
- Production debugging and reliability

## Technologies

**Languages:** Python · C++ · CUDA · C · Bash

**Systems:** Multi-process architectures · Real-time data pipelines · High-throughput systems

**Messaging & Storage:** RabbitMQ · MongoDB

**Deployment & Automation:** Ansible · Jenkins

**Operating Systems:** Linux · Windows

**Cloud:** AWS (EC2, S3, CodeArtifact)

## Selected Projects

### [Israeli Queue](https://github.com/navotyaari/Israeli-queue)
Header-only C++17 implementation of the Israeli Queue — a queue in which arriving elements join the tail of a known peer's group rather than the global back. Groups are served consecutively. Includes configurable starvation prevention via group size caps, O(1) amortized enqueue and dequeue, a Catch2 test suite, and nanobench benchmarks. Available via CMake FetchContent.

### [openai-middleware](https://github.com/navotyaari/openai-middleware)
FastAPI proxy between Open WebUI and the OpenAI API. Injects a fixed system prompt for structured document extraction, strips competing system messages, forces JSON response mode, and streams SSE back to the client. Deployed as a three-service Docker Compose stack alongside Open WebUI and PostgreSQL.

### [JiraAgent](https://github.com/navotyaari/JiraAgent)
Two Python-based CLI agents backed by the Claude API. The first provides a conversational interface for day-to-day Jira management — querying, creating, and updating issues. The second runs a structured seven-step design pipeline that produces a set of project documents and creates the resulting tasks directly in Jira. All write operations require explicit confirmation.

### [sport_bets](https://github.com/navotyaari/sport_bets)
Python CLI that scrapes OddsPortal tournament pages with Playwright and computes the expected value of every score prediction per match. Uses the Shin model to remove bookmaker overround from odds markets before calculating probabilities.
