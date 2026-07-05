AI Cybersecurity Asset Intelligence Platform
Overview

An AI-powered cybersecurity asset intelligence platform designed to manage and analyze enterprise assets using a multi-tenant architecture. The system enables natural language querying of assets and provides automated risk scoring, categorization, and executive-level reporting to support data-driven security and operational decisions.

Key Features
Multi-tenant architecture with strict data isolation per organization
Natural language querying of cybersecurity assets using LLM integration (LangChain + OpenAI)
Automated risk scoring engine based on asset type, tags, and exposure context
Asset categorization and enrichment for structured security intelligence
Executive reporting module generating summarized insights for decision-making
RESTful API designed for scalable enterprise integration
Tech Stack
Backend: FastAPI
Database: PostgreSQL
AI Layer: LangChain, OpenAI API
Infrastructure: Docker, Docker Compose
API Style: RESTful APIs
Project Structure
/app – Core application logic (API, services, models)
/services – AI processing, risk scoring, and business logic
/database – Database models and migrations
/tests – Unit and integration tests
docker-compose.yml – Multi-service orchestration
.env.example – Environment configuration template
Setup Instructions
Prerequisites
Docker and Docker Compose installed
OpenAI API key
Environment Configuration

Rename .env.example to .env and configure:

OPENAI_API_KEY=your_api_key_here
Run the Application

Build and start all services:

docker-compose up --build
API Documentation

Once running, access interactive API documentation:

http://localhost:8000/docs
Testing

Run the test suite using:

docker-compose exec api pytest

Tests validate API behavior, database interactions, and AI service integration using mocked external dependencies.

Design Highlights
Multi-tenant isolation ensures strict separation of data per client using tenant identifiers
Idempotent ingestion pipeline prevents duplication and ensures data consistency
AI layer transforms natural language queries into structured database operations
Risk scoring system converts unstructured data into actionable security insights
Designed for scalable enterprise cybersecurity environments
Notes

This project is designed as an enterprise-grade backend system demonstrating AI integration, scalable API design, and data-driven decision-making workflows in cybersecurity operations.
