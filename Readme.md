🚀 Agentic Blog Writing System
Multi-Agent AI Content Generator

Generate high-quality, structured blog posts automatically using a multi-agent AI system that mimics a real editorial workflow.

📌 Overview

This project is an AI-powered blog generation system that takes a single topic as input and produces a complete, well-structured article.

Instead of using a single LLM call, it uses multiple intelligent agents working together — just like a real content team (researcher, writer, editor, etc.).

🧠 How It Works

The system follows a multi-agent pipeline:

Planner Agent → Breaks topic into sections

Router Agent → Decides when external research is needed

Researcher Agent → Fetches real-time information (via RAG + web search)

Worker Agents (9+) → Generate content in parallel

Reducer Agent → Combines and refines final output

👉 Result: Faster, more accurate, and well-structured blogs

⚙️ Tech Stack

Language: Python

Framework: LangChain

LLMs: Gemini / OpenAI APIs

RAG: Chroma Vector Database

Web Search: Tavily API

Backend: FastAPI (optional integration ready)

Frontend: Simple GUI interface

🔥 Key Features

✨ Multi-agent orchestration (planner → researcher → writer → editor)

⚡ Parallel content generation (9+ agents for speed)

🌐 Real-time knowledge via RAG + web search

🧩 Dynamic routing based on content needs

🖼️ Automatic image generation & insertion

🧱 Modular, scalable architecture

🧠 Context-aware content generation

📈 Why This Project Matters

Most AI blog tools:

Input → Output (single LLM call)

This system:

Input → Multi-agent collaboration → Research → Structured output

✅ Mimics real-world AI systems
✅ Demonstrates advanced agentic workflows
✅ Shows RAG + tool usage + orchestration

🖥️ Demo Flow
User Input: "Impact of AI on Healthcare"

↓ Planner
Creates structured outline

↓ Router
Decides research needed

↓ Research Agent
Fetches latest data

↓ Worker Agents
Generate sections in parallel

↓ Reducer
Combines into final blog

↓ Output
Complete blog with images