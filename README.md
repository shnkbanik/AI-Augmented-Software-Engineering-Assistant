# AI-Augmented-Software-Engineering-Assistant
An AI-augmented Python desktop application that generates executable Python code from natural language prompts using LLaMA 3.1 8B via Ollama, with integrated PyLint validation.

Developed as part of COS60011 Technology Design Project at 
Swinburne University of Technology, 2026.

---

## Overview

Helping Hand, the AI-supported Software Engineering Assistant addresses the accessibility gap in software development by allowing users to describe a programming requirement in plain English and receive executable Python code as a response.

---

## Features

- Natural language to Python code generation
- Locally hosted LLM
- Three-layer prompt engineering strategy for reliable code-only output
- Integrated PyLint validation with in-app feedback
- User authentication (login, register, guest access)

---

## Prerequisites

- Python 3.10 or higher
- Ollama installed
- LLaMA 3.1 8B model pulled via Ollama
- pip packages: requests, pylint

---

## Installation and Setup

### Step 1 — Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Augmented-Software-Engineering-Assistant.git
cd AI-Augmented-Software-Engineering-Assistant
```

### Step 2 — Install Python dependencies

```bash
pip install requests pylint
```

### Step 3 — Install Ollama

Download and install Ollama

### Step 4 — Download the LLaMA 3.1 8B model

```bash
ollama pull llama3.1:8b
```

This downloads approximately 4.7 GB. Only required once.

### Step 5 — Start Ollama

Open a terminal and run:

```bash
ollama serve
```

Keep this terminal open.

### Step 6 — Run the application

Open a second terminal in the project folder and run:

```bash
python main.py
```

---
