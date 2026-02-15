# CDP Gateway Design

**Date:** 2026-02-15
**Status:** Approved

## Overview

A Kubernetes-based gateway that dynamically allocates isolated browser sandboxes and proxies Chrome DevTools Protocol (CDP) WebSocket connections. Built using agent-sandbox for orchestration and nickel for lightweight browser containers.

## Goals

- Provide session-based CDP access via `/sessions/{sessionId}` WebSocket endpoint
- Maintain warm pool of 10 ready browser containers for fast session startup
- Simple session lifecycle: claim on connect, unclaim on disconnect
- Run locally on kind cluster for development

## Non-Goals (for MVP)

- Auto-replenishing warm pool
- Reconnection grace period
- WebRTC signaling proxy (only CDP for now)
- Production deployment (GKE, load balancing, etc.)
- Metrics and tracing

---

## Architecture

### System Components

1. **Nickel Container Image** - Browser container with CDP endpoints, built with Nix
2. **Kubernetes Cluster (kind)** - Local cluster with agent-sandbox controller installed (v0.1.1)
3. **SandboxTemplate** - K8s resource defining the nickel warm pool (replicas: 10)
4. **CDP Gateway** - Python 3.13 FastAPI service that:
   - Proxies WebSocket connections to nickel sandboxes
   - Manages session-to-sandbox mapping via K8s labels
   - Claims/unclaims sandboxes using k8s-agent-sandbox client

### Deployment Architecture

```
Client (CDP tool/browser)
    |
    | ws://localhost:8080/sessions/{sessionId}
    v
CDP Gateway (FastAPI)
    |
    | k8s-agent-sandbox client
    v
Kubernetes API
    |
    v
Nickel Sandbox Pods (warm pool of 10)
    - Port 9222: CDP endpoint
    - Labels: session-id={sessionId}
```

### Key Design Decisions

- Gateway runs as a single pod (can scale horizontally later)
- Session state lives in Kubernetes labels - no external database
- Warm pool managed by SandboxTemplate (agent-sandbox feature)
- Gateway port: 8080 (configurable)
- No background cleanup task - lifecycle is synchronous with WebSocket

---

## Components Detail

### 1. Nickel Image Build & Registry

- Build using existing Dockerfile with Nix (keep existing setup)
- Load into kind: `kind load docker-image nickel:latest --name <cluster-name>`
- SandboxTemplate references `image: nickel:latest` with `imagePullPolicy: IfNotPresent`
- Environment variables:
  - `NICKEL_APP_PORT=9000` (health, signaling - not proxied initially)
  - `NICKEL_BROWSER_OPTS_CDP_PORT=9222` (CDP endpoint - proxied)

### 2. Agent-Sandbox Setup

- Install controller: `kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v0.1.1/manifest.yaml`
- Create SandboxTemplate YAML for nickel with `replicas: 10`
- Template includes resource limits, security context, network policies

### 3. CDP Gateway Service

**Structure:**
```
cdp-gateway/
├── main.py              # FastAPI app, WebSocket routes
├── session_manager.py   # Session lifecycle, K8s integration
├── proxy.py             # WebSocket proxy logic
├── requirements.txt     # FastAPI, k8s-agent-sandbox, websockets
├── Dockerfile           # Python 3.13 image
└── k8s/
    ├── gateway-deployment.yaml
    ├── gateway-service.yaml
    └── nickel-template.yaml
```

**Key Gateway Features:**
- `/sessions/{sessionId}` - WebSocket endpoint, upgrade to WS, proxy to nickel
- `/health` - Health check endpoint
- Session manager uses `k8s-agent-sandbox` client to claim/unclaim
- Proxy handles bidirectional WebSocket forwarding

### 4. Kubernetes Resources

- Namespace: `default` (configurable)
- Gateway ServiceAccount with RBAC to read/write Sandbox resources
- Gateway Service (NodePort or port-forward for local access)

---

## Data Flow

### Session Creation & Connection

1. Client → `ws://gateway:8080/sessions/abc123`
2. Gateway receives WebSocket upgrade request
3. Session Manager:
   - Query K8s: List Sandboxes with label `session-id=abc123`
   - If found: Get sandbox IP/hostname (reusing existing sandbox)
   - If not found:
     - Use k8s-agent-sandbox client to claim from nickel-template
     - Add label: `session-id=abc123`
     - Get sandbox IP/hostname
4. Gateway connects to sandbox CDP endpoint:
   - Discovery: `GET http://<sandbox-ip>:9222/json` to find WebSocket URL
   - Connect to `ws://<sandbox-ip>:9222/devtools/browser/<guid>`
5. Proxy bidirectional WebSocket traffic between client ↔ sandbox
6. Store active connection: `{sessionId: (client_ws, sandbox_ws, sandbox_name)}`

### Session Disconnect & Cleanup

1. Client WebSocket closes (any reason)
2. Gateway detects close event
3. Session Manager:
   - Close sandbox WebSocket connection
   - Use k8s-agent-sandbox client to unclaim sandbox immediately
   - Remove from active connections map
4. Sandbox pod terminates or returns to pool (agent-sandbox handles this)

**No background cleanup task needed** - lifecycle is synchronous with WebSocket connection.

---

## Error Handling

### Sandbox Claim Failures

- **Warm pool exhausted** (all 10 sandboxes claimed): Return HTTP 503 "No available sandboxes" before WebSocket upgrade
- **K8s API errors**: Return HTTP 500, log error details
- **Timeout waiting for sandbox readiness**: Return HTTP 504, unclaim sandbox if partially created

### CDP Discovery Failures

- **Cannot reach sandbox `:9222/json`**: Retry 3 times with 1s delay, then fail WebSocket upgrade with error message
- **Invalid CDP response**: Log and return error to client

### WebSocket Proxy Errors

- **Sandbox WebSocket closes unexpectedly**: Close client WebSocket with same close code, unclaim sandbox
- **Client sends malformed CDP messages**: Pass through to sandbox (let CDP handle validation)
- **Network errors during proxy**: Close both connections, unclaim sandbox, log error

### Cleanup Failures

- **Unclaim fails** (K8s API error): Log error, retry once after 5s, then log and continue (sandbox may leak - manual cleanup needed)
- **Sandbox stuck terminating**: Log warning, continue (K8s will eventually clean up)

### Health Checks

- Gateway `/health` endpoint: Check K8s API connectivity, return 200 if healthy
- Don't check individual sandboxes (too expensive, agent-sandbox handles pod health)

### Logging Strategy

- **INFO**: Session lifecycle events (claim, connect, disconnect)
- **WARNING**: Retry attempts, cleanup failures
- **ERROR**: Failures that prevent session creation
- **Format**: Structured JSON for easy parsing

---

## Testing Strategy

### Unit Tests (pytest)

- Session manager logic (claim/unclaim, label management)
- WebSocket proxy message forwarding
- Error handling paths
- Mock `k8s-agent-sandbox` client and K8s API calls

### Integration Tests (local kind cluster)

**Setup:**
1. Install agent-sandbox controller
2. Build and load nickel image
3. Deploy nickel SandboxTemplate
4. Deploy gateway

**Test Cases:**
- **Happy path**: Connect, send CDP command, receive response, disconnect
- **Multiple sessions**: Connect 3 different sessionIds concurrently
- **Session reuse**: Connect to same sessionId twice (should reuse sandbox)
- **Pool exhaustion**: Try to create 11 sessions (11th should fail with 503)
- **Disconnect cleanup**: Verify sandbox is unclaimed after disconnect
- **CDP discovery**: Verify gateway correctly discovers WebSocket URL from `/json`

**Manual Testing:**
- Use Chrome DevTools with custom remote target: `ws://localhost:8080/sessions/test123`
- Or use `wscat` to test WebSocket proxying
- Verify with `kubectl get sandboxes` that resources are created/cleaned up

### Observability

- Structured logging (JSON format) for easy parsing
- Metrics (optional for MVP): Active sessions count, claim failures, unclaim failures
- No tracing needed initially

---

## Implementation Phases

### Phase 1: Infrastructure Setup
- Set up kind cluster
- Install agent-sandbox controller
- Build and load nickel image
- Create nickel SandboxTemplate

### Phase 2: Gateway Core
- Python 3.13 environment setup
- FastAPI app skeleton
- Session manager with k8s-agent-sandbox client
- WebSocket proxy implementation

### Phase 3: Integration & Testing
- Deploy gateway to kind
- Integration tests
- Manual testing with CDP clients
- Documentation

---

## Future Enhancements (Post-MVP)

- Auto-replenishing warm pool
- Reconnection grace period with timeout tracking
- WebRTC signaling proxy (`:9000/signal`)
- Horizontal scaling of gateway
- Metrics and observability (Prometheus, Grafana)
- Production deployment patterns (GKE, Ingress, TLS)
- Session affinity for multi-pod gateway deployments
