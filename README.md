# AgentsVille Trip Planner

## Project Overview

AgentsVille Trip Planner is a multi-stage AI assistant designed to help travelers plan personalized trips to the fictional city of AgentsVille. Built as a Jupyter Notebook application, it demonstrates advanced AI reasoning, planning, and tool use.

### Scenario
A traveler wants a custom itinerary for AgentsVille, based on their preferences (e.g., interests, duration, budget). The AI Trip Planner:
- Understands user preferences and constraints
- Generates a detailed, day-by-day itinerary tailored to the traveler
- Refines and enhances the plan using external tools and information

### Project Components

#### 1. Expert Planner (Initial Itinerary Generation)
- The AI acts as an expert travel planner.
- It takes user preferences (destination, duration, interests, budget) and generates a structured, day-by-day itinerary for AgentsVille.
- The output is a JSON object matching a Pydantic model.
- Focuses on prompt engineering to guide the LLM in producing structured, logical plans.

#### 2. Resourceful Assistant (Itinerary Enhancement with Tool-Using ReAct Agent)
- After the initial itinerary, users may ask questions or request changes.
- The AI Travel Assistant analyzes these requests and determines if it should use any available "tools" (e.g., a simulated activities API).
- The agent reasons about the request, acts by calling tools, and observes the results.
- It uses these observations to further refine the itinerary or answer the user’s questions.

### Key Skills Developed
- Prompt engineering for structured LLM output
- Orchestrating multi-step reasoning and planning
- Simulating tool use and integrating external information into AI workflows

This project is about building an AI system that reasons, plans, and interacts with tools to deliver a truly helpful, dynamic trip planning experience.