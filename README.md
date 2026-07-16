# CareerTwin

**Your Personal AI Career Agent**

A private, local-first web platform where an intelligent agent knows your entire professional background and helps you with job applications, interviews, career planning, and more.

Built with a modern stack: **Next.js + TypeScript**, **FastAPI**, **LangGraph**, and **PostgreSQL + pgvector**.

![CareerTwin Hero](https://via.placeholder.com/1200x500/1a1a2e/ffffff?text=CareerTwin+-+Your+AI+Career+Companion)

## ✨ Features

- **Fully Local & Private** — Your data never leaves your machine
- **Smart Document Understanding** — Upload resumes, project descriptions, performance reviews, LinkedIn exports, etc.
- **Multi-Agent System** powered by LangGraph
  - Retrieval agent for accurate context
  - Reasoning & tailoring agent
  - Interview coach
  - Critic agent for quality control
- **Beautiful Chat Interface** with streaming responses
- **Resume & Cover Letter Tailoring**
- **Interview Simulation & Preparation**
- **Recruiter Sharing** (secure, time-limited links)

## Tech Stack

- **Frontend**: Next.js 15 (App Router) + TypeScript + Tailwind CSS + shadcn/ui
- **Backend**: FastAPI (Python)
- **Orchestration**: LangGraph
- **Database**: PostgreSQL with pgvector extension
- **Local LLMs**: Ollama
- **Containerization**: Docker Compose

## Quick Start

### Using Docker (Recommended)

```bash
git clone https://github.com/yourusername/careertwin.git
cd careertwin

# Start all services
docker compose up --build
