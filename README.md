<!-- HEADER -->
<h1 align="center">
🌍✈️ Multi-Agent Travel Planner AI
</h1>

<h3 align="center">
🤖 Powered by CrewAI • Gemini • FastAPI • Agentic Intelligence
</h3>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Orbitron&size=22&duration=3000&color=00F7FF&center=true&vCenter=true&width=600&lines=Plan+Trips+Automatically+Using+AI+Agents;CrewAI+Multi-Agent+System;Gemini+Powered+Intelligence;FastAPI+Backend+Architecture;Future+of+Autonomous+Travel+Planning" />
</p>

---

# 🚀 Overview

This project is an **Agentic AI Travel Planner** that uses multiple intelligent agents to automatically create personalized travel plans including:

🗺️ Destination research  
📅 Day-wise itinerary  
💰 Budget estimation  
🏨 Hotel recommendations  
🍽️ Activity suggestions  

All powered by **CrewAI multi-agent orchestration** and **Google Gemini intelligence**

---

# 🧠 Agent Architecture

```mermaid
graph TD

User --> API[FastAPI Server]

API --> Coordinator[Coordinator Agent]

Coordinator --> Planner[Planner Agent]
Coordinator --> Researcher[Research Agent]
Coordinator --> Budget[Budget Agent]
Coordinator --> Itinerary[Itinerary Agent]
Coordinator --> Recommendation[Recommendation Agent]

Researcher --> Gemini[Google Gemini API]

Planner --> Output
Researcher --> Output
Budget --> Output
Itinerary --> Output
Recommendation --> Output

Output --> User
