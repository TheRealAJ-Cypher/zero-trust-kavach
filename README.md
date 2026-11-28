# Zero Trust Kavach (ZTK)

### Agentic AI Security & Trust Enforcement System

**AI proposes. ZTK verifies. Policy controls.**

Zero Trust Kavach (ZTK) is a multi-agent AI security prototype designed to evaluate AI agent actions before they interact with tools, data or simulated system resources.

ZTK combines AI-assisted threat analysis, identity and permission assessment, privacy inspection, risk evaluation and deterministic security policy enforcement to demonstrate a controlled approach to securing AI agent workflows.

---

## Problem Statement

AI agents can interact with external information, retrieve documents, invoke tools and perform multi-step workflows. However, untrusted inputs, excessive permissions, sensitive data exposure and insufficient action validation can introduce security risks.

ZTK explores how a dedicated security layer can independently assess proposed agent actions and enforce security policies before simulated execution.

## Proposed Solution

ZTK implements a multi-agent security workflow that evaluates agent requests and produces one of three outcomes:

- **ALLOW:** The action satisfies applicable security policies.
- **BLOCK:** The action violates a security policy or is prohibited.
- **REQUIRES APPROVAL:** The action requires authorized human review.

AI agents perform security analysis. A deterministic policy engine independently evaluates and enforces authorization decisions.

## Architecture

The system is designed around the following components:

1. Threat Analysis Agent
2. Identity & Permission Auditor
3. Privacy Inspection Agent
4. Risk Evaluation Agent
5. Evidence & Reporting Agent
6. Deterministic Policy Enforcement Engine
7. Sandboxed Mock Tool Environment
8. Security Audit Log & Evaluation Module

## Core Features

- Simulated AI agent tool requests
- Threat and instruction-integrity assessment
- Role-based permission validation
- Sensitive data detection
- Data-transfer policy checks
- Deterministic action enforcement
- Human approval workflow simulation
- Audit logging
- Security scenario testing
- Performance and security evaluation

## Security Scenarios

ZTK is designed to evaluate scenarios involving:

- Untrusted document instructions
- Unauthorized tool invocation
- Excessive permissions
- Sensitive data exposure
- Prohibited data transfers
- Destructive operations requiring approval
- Benign actions and false-positive evaluation
- Policy conflicts

All demonstrations are conducted using synthetic data and simulated tools.

## Technology Stack

- Python
- LangGraph
- Streamlit
- Pydantic
- SQLite
- Microsoft Presidio
- pytest
- Ollama (optional local LLM)

## Project Scope

ZTK is an experimental educational prototype developed to explore defensive security architecture for AI agent systems.

It is not a production security product, enterprise Zero Trust implementation, or independently validated security solution.

## Evaluation

The prototype will be evaluated using controlled security scenarios and metrics including:

- Policy violation prevention rate
- False positive rate
- False negative rate
- Decision latency
- Audit completeness
- Human approval rate

Metrics will be reported based on actual test results.

## CS50 Introduction to Cybersecurity

This project is being developed as a final project for CS50's Introduction to Cybersecurity.

The project explores concepts related to:

- Securing Accounts
- Securing Data
- Securing Systems
- Securing Software
- Preserving Privacy

### Case Study

The project research examines a documented security vulnerability disclosure affecting an AI agent framework and investigates defensive architecture principles for protecting AI agent tool integrations.

Case study details, references and technical analysis will be documented in the project report.

## Repository Structure

The repository contains the application, security policies, simulated tools, tests, evaluation scripts and documentation.

## Disclaimer

ZTK is an educational defensive cybersecurity project. It does not execute real-world offensive operations, access production infrastructure or authorize real security-sensitive actions.

---

Developed as an exploration of Agentic AI, cybersecurity, Zero Trust principles, security automation and responsible AI engineering.
