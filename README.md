# TripMate AI ✈️ — Travel Planning, Reimagined with AI Agents

An intelligent, open-source travel assistant that converts your natural language trip requests into complete, actionable travel plans — including flights, hotels, and a day-by-day itinerary. Built with a multi-agent architecture powered by LangGraph, LangChain, and FastAPI.

---

## The Big Picture 🌍

Travel planning is messy. You jump between flight aggregators, hotel booking sites, and note-taking apps just to piece together a single trip.

**TripMate AI** changes that.

It brings together a team of specialized AI agents — each responsible for a different part of your trip — and orchestrates them into a seamless, conversational experience. You speak your plan. The agents do the rest.

---

## What It Does 🧭

| Feature | Description |
|--------|-------------|
| ✈️ **Flight Discovery** | Fetches real-time flight options via AviationStack |
| 🏨 **Hotel Intelligence** | Searches and recommends accommodations using Tavily |
| 🧠 **Agent Orchestration** | Coordinates multiple agents using LangGraph workflows |
| 📅 **Itinerary Generation** | Builds structured, day-by-day travel plans |
| 💬 **Conversational UI** | Interactive web interface with persistent session memory |
| 🔁 **State Persistence** | Saves conversation history using PostgreSQL |

---

## Technology Stack 🧰

```text
Frontend      → HTML, CSS, JavaScript (with Jinja2 templating)
Backend       → FastAPI (Python)
AI Framework  → LangGraph + LangChain
LLM Provider  → Groq
Database      → PostgreSQL
APIs          → AviationStack (flights), Tavily (search)

---

## Project Anatomy 📁
.
├── app.py                  # Application entry point
├── backend.py              # LangGraph workflow and agent logic
├── requirements.txt        # Dependencies
├── templates/              # HTML templates for the UI
├── static/                 # Static assets (CSS, JS, images)
└── tools/                  # Flight and search tool integrations

## Behind the Scenes: Agent Workflow 🔄
User Request
      │
      ▼
┌─────────────────┐
│  Flight Agent   │ ── Searches flight options
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  Hotel Agent    │ ── Finds accommodation recommendations
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  Itinerary Agent│ ── Builds a structured travel plan
└─────────────────┘
      │
      ▼
┌─────────────────┐
│  Final Agent    │ ── Formats and presents the final response
└─────────────────┘
      │
      ▼
  User Response
