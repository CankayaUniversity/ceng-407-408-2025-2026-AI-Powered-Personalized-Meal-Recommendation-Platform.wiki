← [Home](Home)

# System Architecture & Design

## Overview
The system is designed using a modular architecture that separates frontend, backend,
and AI-related components. This separation improves maintainability, scalability, and
future extensibility by allowing each component to be developed and evolved independently.

---

## High-Level Architecture
The platform consists of the following main components:

- Frontend Layer
- Backend Layer
- AI / Recommendation Module
- Data Storage Layer

The interaction between these components is illustrated in the high-level system
architecture diagram below.

![System Architecture Diagram](https://github.com/user-attachments/assets/dede4f9d-d6d8-4b2f-8b3c-17f33fbdb64c)

*Figure 1. High-level system architecture showing the interaction between frontend,
backend, AI recommendation module, and data storage layer.*

---

## Frontend
The frontend component is responsible for user interaction, including:
- Collecting user preferences and dietary information
- Displaying personalized meal recommendations
- Providing a user-friendly and responsive interface

The frontend communicates with the backend through RESTful API calls and does not
directly interact with the AI module or database.

---

## Backend
The backend acts as an intermediary between the frontend and the AI recommendation
module. Its responsibilities include:
- Handling API requests from the frontend
- Managing user data and preferences
- Coordinating recommendation requests
- Communicating with the AI module via HTTP-based APIs

This design ensures that business logic and data processing are centralized within
the backend layer.

---

## AI / Recommendation Module
The AI module represents the core intelligence of the system. It is designed as an
independent component that can be accessed through the backend.

Its responsibilities include:
- Processing user preferences and available ingredient data
- Applying recommendation logic or AI-based models
- Generating personalized meal suggestions

The modular design allows the AI module to be replaced or improved in future iterations
without affecting other system components.

---

## System Workflow
This section describes the overall workflow of the system from user interaction to the
generation of personalized meal recommendations.

The workflow starts when the user submits preferences and available ingredients through
the frontend interface. The backend processes this input, constructs a structured request
for the AI recommendation module, and sends it via a RESTful API. The AI module generates
a personalized recommendation, which is then processed by the backend and returned to
the frontend for presentation to the user.

![System Workflow Diagram](https://github.com/user-attachments/assets/95ff74c0-f1a8-43c2-af35-2030fc05acf5)

*Figure 2. System workflow illustrating the flow of data and requests between the
frontend, backend, AI recommendation module, and the user.*

---

## Technology Stack (Planned)
- Frontend: Web-based UI framework
- Backend: RESTful API architecture
- Build Tool: Gradle
- Version Control: Git & GitHub

This architecture is reflected in the initial repository structure, where backend and
frontend modules were created according to the planned design.

← [Home](Home)
