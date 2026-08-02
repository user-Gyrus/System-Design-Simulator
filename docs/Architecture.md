# System Architecture

## Overview

The System Design Simulator is an interactive educational application that allows users to design distributed system architectures and observe how requests move through them. Rather than recreating cloud platforms such as AWS or Kubernetes, the simulator focuses on helping users understand the concepts behind modern distributed systems through visual simulations.

The application is intentionally designed with a clear separation between the user interface, the simulation logic, and future backend services. This separation allows each part of the system to evolve independently while keeping the codebase maintainable as new features are introduced.

---

## Why is the UI separated from the Simulation Engine?

The user interface is responsible only for displaying information and handling user interactions such as dragging components, connecting nodes, configuring properties, and starting simulations.

The Simulation Engine is responsible for executing the simulation itself. It determines how requests travel through the architecture, calculates latency and throughput, handles failures, and updates the metrics displayed to the user.

Separating these responsibilities follows the principle of **Separation of Concerns**. The UI should never contain business logic, and the simulation logic should never depend on how the interface is rendered. This makes the engine easier to test, reuse, and extend.

---

## Why is the backend shown even though it is not implemented?

Although the first phase of the project is entirely frontend-based, the long-term vision includes a Spring Boot backend and a PostgreSQL database.

Including these components in the architecture diagram communicates the intended direction of the project and helps guide architectural decisions from the beginning. By considering future persistence and APIs early, the frontend can be designed to integrate with backend services later without major restructuring.

The backend will eventually provide REST APIs for saving diagrams, loading existing simulations, and supporting future production features such as authentication and collaboration.

---

## Why is the Simulation Core separate from the UI?

The Simulation Core represents the domain of the application. It describes concepts such as nodes, connections, requests, events, and other entities involved in a distributed system simulation.

The core is independent of Angular and the user interface. Whether the simulation is visualized through a web application, a desktop application, or even a command-line interface, the underlying core should remain the same.

Keeping the core independent makes the simulator easier to maintain, easier to test, and more adaptable to future requirements.

---

## Future Evolution

The current architecture represents the initial foundation of the project. As development progresses, additional modules such as caching, event queues, load balancers, WebSockets, authentication, and monitoring will be introduced while preserving the separation between presentation, simulation, and infrastructure.

# Project Architecture Vision

The System Design Simulator is designed using a layered architecture that separates presentation, domain logic, and infrastructure concerns.

## Major Modules

### Angular Frontend

Responsible for rendering the user interface and handling user interactions.

### Canvas Workspace

Provides an interactive environment where users design distributed system architectures.

### Simulation Engine

Executes simulations, processes requests, calculates metrics, and models system behavior.

### Simulation Domain

Contains the core domain models such as nodes, edges, requests, events, and future infrastructure components.

### Spring Boot Backend (Future)

Provides REST APIs for persistence, collaboration, and future production features.

### PostgreSQL (Future)

Stores user-created diagrams, simulation configurations, and other persistent data.

---

## Project Scope

### Phase 1

- Angular frontend
- Interactive canvas
- Local simulation
- No backend

### Phase 2

- Simulation engine
- Graph traversal
- Event queue
- Request animation

### Phase 3

- Spring Boot
- REST APIs
- PostgreSQL persistence

### Phase 4

- Advanced distributed system components

### Phase 5

- Production-ready infrastructure