Architecture Draft

System Overview
- Frontend: React + TypeScript + Vite
- Backend (later): Spring Boot REST API
- Contract-first integration between frontend and backend

Frontend Boundaries
- UI layer: pages/components
- Domain layer: chess clock rules and time transitions
- Service layer: API interface + adapters (mock/rest)

Backend Boundaries (planned)
- Session lifecycle endpoints
- Clock action endpoints (start/pause/resume/switch/reset)
- Validation and error handling strategy

Decisions To Lock
- [ ] Session model shape
- [ ] Time control model (base + increment)
- [ ] Error response format
- [ ] Client polling vs push updates (future websocket?)

Non-Goals For First Pass
- Authentication
- Persistence beyond in-memory
- Multiplayer synchronization
