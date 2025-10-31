# SafeRoute Live

A live, safety-first routing web app. It fuses static data (e.g., streetlights), predictive heuristics (e.g., late-night risk), and real-time events (e.g., accidents, protests) to guide users on safer routes.

## Team Setup Rules (enforced)
- Branching and PRs:
  - Everyone works in feature branches and opens PRs. Only the Pitch Lead merges.
  - Examples: `frontend-ui`, `backend-api`, `backend-sockets`, `ai-llm`.
- Contracts First:
  - Follow the HTTP and WebSocket contracts below exactly. Mock first, then integrate.
- Module Style:
  - Frontend uses ES6 `import`/`export`.
  - Backend and AI use CommonJS `require`/`module.exports`.
- Mock-Then-Swap:
  - Frontend Phase 2 must use `/frontend/mock/route.json` matching the `POST /api/getRoute` response shape, then swap to real API.
- Function Calling (LLM):
  - `getChatRouteParams(query)` MUST return strict JSON only, no prose.
- Test Independently:
  - Backend endpoints tested with curl/Postman before frontend connects.
  - AI functions runnable via `node ai/*.js`.
- Linting:
  - Run `npx eslint .` in your folder before opening PRs. Fix errors.
- Real-time Events:
  - Socket event names and payloads must match the contracts below.
- Staging:
  - Pitch Lead creates `staging` before demo; all features merge into `staging` for full-system testing.

## Interface Contracts

### HTTP API (Backend)
Base URL examples:
- Local backend: `http://localhost:4000`
- Frontend dev server proxied to backend: `/api/*`

#### POST `/api/getRoute`
- Purpose: Compute a route using Mapbox Directions + safety scoring.
- Request (JSON):
```json
{
  "start": { "lat": 37.7749, "lng": -122.4194 },
  "end": { "lat": 37.7849, "lng": -122.4094 },
  "time": "2025-10-31T01:30:00.000Z"  
}
```
- Response (JSON):
```json
{
  "routeGeometry": {
    "type": "Feature",
    "geometry": { "type": "LineString", "coordinates": [[-122.4194,37.7749], [-122.4094,37.7849]] },
    "properties": { "distance": 1234, "duration": 567 }
  },
  "averageSafetyScore": 0.82,
  "scoresByCoord": [
    { "lat": 37.7749, "lng": -122.4194, "score": 0.8 },
    { "lat": 37.7849, "lng": -122.4094, "score": 0.85 }
  ]
}
```
- Notes:
  - `routeGeometry` must be a valid GeoJSON Feature with LineString geometry.
  - `averageSafetyScore` is 0–1 (1 safest).
  - Backend uses in-memory `safetyScores` Map and predictive adjustment.

#### POST `/api/getRouteFromChat`
- Purpose: Natural-language query to route.
- Request (JSON):
```json
{
  "query": "Find me the safest, best-lit route to the train station",
  "origin": { "lat": 37.7749, "lng": -122.4194 },
  "preferences": ["safest", "well-lit"]
}
```
- Response (JSON):
```json
{
  "routeGeometry": {
    "type": "Feature",
    "geometry": { "type": "LineString", "coordinates": [[-122.4194,37.7749], [-122.4094,37.7849]] },
    "properties": { "distance": 1234, "duration": 567 }
  },
  "averageSafetyScore": 0.82,
  "parsed": {
    "coords": [ -122.4094, 37.7849 ],
    "preference": "well-lit"
  }
}
```
- Notes:
  - Backend calls `getChatRouteParams(query)` from AI module to resolve destination and preference.
  - Backend then calls its internal `getRoute` logic (same as above) and returns the same shape with an extra `parsed` field.

#### POST `/api/trigger-event`
- Purpose: Inject or stream a live event that impacts safety scores and triggers broadcasts.
- Request (JSON):
```json
{
  "lat": 37.779, "lng": -122.414,
  "severity": 0.6,
  "type": "accident",
  "message": "Accident near 5th & Market"
}
```
- Response (JSON):
```json
{ "ok": true }
```
- Notes:
  - Backend updates in-memory `safetyScores` and calls `broadcastSafetyUpdate(lat, lng, newScore)`.

### WebSocket Events (socket.io)
- Namespace: root (`/`)
- Rooms: `roomId` used for “Walk With Me” sharing.

#### Heatmap Broadcast
- Server → All: `safety-update`
```json
{ "lat": 37.779, "lng": -122.414, "newScore": 0.4, "updatedAt": 1730342400000 }
```

#### Proactive Alert
- Server → Room: `route-alert`
```json
{ "message": "Warning! Accident reported on your route!", "reroute": true }
```

#### Walk With Me
- Client → Server: `start-sharing`
```json
{ "roomId": "abc123", "userId": "walker-1", "routeGeometry": { "type": "Feature", "geometry": { "type": "LineString", "coordinates": [] }, "properties": {} } }
```
- Client → Server: `join-room`
```json
{ "roomId": "abc123" }
```
- Client → Server: `location-update`
```json
{ "roomId": "abc123", "lat": 37.779, "lng": -122.414 }
```
- Server → Room: `friend-location-update`
```json
{ "lat": 37.779, "lng": -122.414, "currentSafetyScore": 0.76 }
```

### Internal Backend Contracts
- In-memory DB:
  - `const safetyScores = new Map();`
  - Key helper: `getScoreKey(lat, lng) => "{latFixed4},{lngFixed4}"` using 4 decimal places (≈11m precision).
    - Example: `37.7749,-122.4194`
- Predictive Heuristic (provided by AI module):
  - `getPredictiveSafetyScore(baseScore: number, time: Date): number`
    - Example behavior: reduce score during 22:00–05:00 by ~30%.
- LLM Parser (provided by AI module):
  - `async getChatRouteParams(query: string): Promise<{ coords: [lng, lat], preference: string }>`
    - Must return strict JSON only.

### Frontend Integration Notes
- Mapbox GL JS:
  - Add sources/layers with the following IDs:
    - `route-source` + `route-line`
    - `heatmap-source` + `heatmap-layer`
- Sockets:
  - Listen for `safety-update` to update heatmap source data via `map.getSource('heatmap-source').setData(geojson)`.
  - Listen for `route-alert` to:
    - Trigger speech: `window.speechSynthesis.speak(new SpeechSynthesisUtterance(message));`
    - Immediately re-fetch route and redraw.

## Project Structure
```
/frontend
/backend
/ai
```

## Getting Started
- Pitch Lead
  - Create GitHub repo, push this starter, share with team.
- Frontend
  - `cd frontend && npm install`
- Backend
  - `cd backend && npm install`
- AI
  - Use CommonJS and provide `ai/predict.js` and `ai/chat.js` to backend.
