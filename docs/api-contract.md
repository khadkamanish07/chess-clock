API Contract Draft (Spring Boot Later)

Base Path
- /api

Resource: Session
- [ ] Define session identifier format
- [ ] Define full session state response payload
- [ ] Define server timestamp conventions

Planned Endpoints
- POST /sessions
- GET /sessions/{id}
- POST /sessions/{id}/actions/start
- POST /sessions/{id}/actions/pause
- POST /sessions/{id}/actions/resume
- POST /sessions/{id}/actions/switch
- POST /sessions/{id}/actions/reset

Request/Response TODO
- [ ] Add request body schema per endpoint
- [ ] Add response body schema per endpoint
- [ ] Add validation rules and constraints
- [ ] Add error codes and message format

Compatibility Notes
- Keep payloads stable for frontend adapter interface.
- Version API only if breaking changes are introduced.
