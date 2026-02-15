# CDP Gateway Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a Kubernetes-based gateway that dynamically allocates browser sandboxes and proxies CDP WebSocket connections.

**Architecture:** FastAPI service that uses k8s-agent-sandbox to claim nickel browser containers from a warm pool, proxies CDP WebSocket traffic using session-based routing, and cleans up on disconnect.

**Tech Stack:** Python 3.13, FastAPI, k8s-agent-sandbox, websockets, kind, agent-sandbox v0.1.1, nickel (Rust/Nix)

---

## Phase 1: Infrastructure Setup

### Task 1: Verify kind cluster and install agent-sandbox

**Files:**
- None (infrastructure setup)

**Step 1: Check kind cluster exists**

Run: `kind get clusters`
Expected: Output shows cluster name (e.g., "kind")

**Step 2: If no cluster, create one**

Run: `kind create cluster --name cdp-gateway`
Expected: Cluster created successfully

**Step 3: Install agent-sandbox controller**

Run:
```bash
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v0.1.1/manifest.yaml
```
Expected: Resources created (CRDs, controller deployment)

**Step 4: Verify controller is running**

Run: `kubectl get pods -n agent-sandbox-system`
Expected: Controller pod in Running state

**Step 5: Verify CRDs are installed**

Run: `kubectl get crd sandboxes.agentic.k8s.io sandboxtemplates.agentic.k8s.io`
Expected: Both CRDs listed

---

### Task 2: Build and load nickel image

**Files:**
- Existing: `nickel/nickel/Dockerfile`
- Existing: `nickel/nickel/flake.nix`

**Step 1: Build nickel image**

Run:
```bash
cd nickel/nickel
docker build -t nickel:latest .
```
Expected: Image builds successfully (may take 10-15 minutes due to Nix)

**Step 2: Load image into kind cluster**

Run:
```bash
kind load docker-image nickel:latest --name cdp-gateway
```
(If cluster has different name, use that instead)

Expected: Image uploaded to cluster

**Step 3: Verify image is available**

Run:
```bash
docker exec cdp-gateway-control-plane crictl images | grep nickel
```
Expected: nickel:latest listed

---

### Task 3: Create nickel SandboxTemplate

**Files:**
- Create: `k8s/nickel-template.yaml`

**Step 1: Create k8s directory**

Run: `mkdir -p k8s`

**Step 2: Write SandboxTemplate manifest**

Create `k8s/nickel-template.yaml`:

```yaml
apiVersion: agentic.k8s.io/v1alpha1
kind: SandboxTemplate
metadata:
  name: nickel-template
  namespace: default
spec:
  replicas: 10
  template:
    spec:
      containers:
      - name: nickel
        image: nickel:latest
        imagePullPolicy: IfNotPresent
        env:
        - name: NICKEL_APP_PORT
          value: "9000"
        - name: NICKEL_BROWSER_OPTS_CDP_PORT
          value: "9222"
        ports:
        - containerPort: 9000
          name: app
          protocol: TCP
        - containerPort: 9222
          name: cdp
          protocol: TCP
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "1000m"
        securityContext:
          runAsNonRoot: false
          capabilities:
            add:
            - SYS_ADMIN
```

**Step 3: Apply SandboxTemplate**

Run: `kubectl apply -f k8s/nickel-template.yaml`
Expected: sandboxtemplate.agentic.k8s.io/nickel-template created

**Step 4: Verify warm pool is being created**

Run: `kubectl get sandboxes -l template-name=nickel-template`
Expected: 10 sandboxes in Creating or Ready state (may take 1-2 minutes)

**Step 5: Wait for sandboxes to be ready**

Run: `kubectl wait --for=condition=Ready sandbox -l template-name=nickel-template --timeout=300s`
Expected: All 10 sandboxes ready

**Step 6: Commit**

```bash
git add k8s/nickel-template.yaml
git commit -m "feat: add nickel SandboxTemplate with warm pool of 10

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Phase 2: Gateway Core

### Task 4: Set up Python project structure

**Files:**
- Create: `gateway/requirements.txt`
- Create: `gateway/main.py`
- Create: `gateway/session_manager.py`
- Create: `gateway/proxy.py`
- Create: `gateway/.python-version`
- Create: `gateway/README.md`

**Step 1: Create gateway directory**

Run: `mkdir -p gateway`

**Step 2: Set Python version**

Create `gateway/.python-version`:
```
3.13.1
```

**Step 3: Write requirements.txt**

Create `gateway/requirements.txt`:
```
fastapi==0.115.0
uvicorn[standard]==0.32.0
websockets==14.1
k8s-agent-sandbox==0.1.1
kubernetes==31.0.0
pydantic==2.10.0
pydantic-settings==2.6.0
httpx==0.28.0
pytest==8.3.0
pytest-asyncio==0.24.0
pytest-mock==3.14.0
```

**Step 4: Create stub files**

Create `gateway/main.py`:
```python
# Gateway entrypoint - FastAPI app
```

Create `gateway/session_manager.py`:
```python
# Session lifecycle and K8s integration
```

Create `gateway/proxy.py`:
```python
# WebSocket proxy logic
```

Create `gateway/README.md`:
```markdown
# CDP Gateway

FastAPI-based CDP proxy for agent-sandbox browser containers.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
uvicorn main:app --host 0.0.0.0 --port 8080 --reload
```
```

**Step 5: Create virtual environment and install dependencies**

Run:
```bash
cd gateway
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
Expected: All packages installed successfully

**Step 6: Commit**

```bash
git add gateway/
git commit -m "feat: initialize Python gateway project structure

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 5: Implement session manager - claim logic

**Files:**
- Modify: `gateway/session_manager.py`
- Create: `gateway/tests/test_session_manager.py`

**Step 1: Write the failing test**

Create `gateway/tests/test_session_manager.py`:

```python
import pytest
from unittest.mock import AsyncMock, MagicMock
from session_manager import SessionManager


@pytest.mark.asyncio
async def test_claim_new_sandbox():
    """Test claiming a new sandbox when session doesn't exist"""
    # Mock k8s-agent-sandbox client
    mock_client = AsyncMock()
    mock_sandbox = MagicMock()
    mock_sandbox.name = "sandbox-abc123"
    mock_sandbox.status.pod_ip = "10.0.0.5"
    mock_client.claim.return_value = mock_sandbox

    # Mock kubernetes client (for label query)
    mock_k8s = MagicMock()
    mock_k8s.list_namespaced_custom_object.return_value = {"items": []}

    manager = SessionManager(
        namespace="default",
        template_name="nickel-template",
        k8s_client=mock_k8s,
        sandbox_client=mock_client
    )

    session_id = "test-session-123"
    sandbox = await manager.claim_sandbox(session_id)

    assert sandbox.name == "sandbox-abc123"
    assert sandbox.status.pod_ip == "10.0.0.5"
    mock_client.claim.assert_called_once()
```

**Step 2: Run test to verify it fails**

Run: `cd gateway && pytest tests/test_session_manager.py::test_claim_new_sandbox -v`
Expected: FAIL with "No module named 'session_manager'" or "SessionManager not defined"

**Step 3: Write minimal implementation**

Modify `gateway/session_manager.py`:

```python
"""Session lifecycle and Kubernetes integration"""
import logging
from typing import Optional
from kubernetes import client as k8s_client
from agentic_sandbox import SandboxClient

logger = logging.getLogger(__name__)


class SessionManager:
    """Manages CDP session lifecycle using agent-sandbox"""

    def __init__(
        self,
        namespace: str,
        template_name: str,
        k8s_client: k8s_client.CustomObjectsApi,
        sandbox_client: SandboxClient
    ):
        self.namespace = namespace
        self.template_name = template_name
        self.k8s_client = k8s_client
        self.sandbox_client = sandbox_client

    async def claim_sandbox(self, session_id: str):
        """
        Claim a sandbox for the given session ID.

        First checks if a sandbox with this session-id label already exists.
        If not, claims a new one from the warm pool and labels it.
        """
        # Check if sandbox already exists for this session
        existing = await self._find_sandbox_by_session(session_id)
        if existing:
            logger.info(f"Reusing existing sandbox for session {session_id}")
            return existing

        # Claim new sandbox from warm pool
        logger.info(f"Claiming new sandbox for session {session_id}")
        sandbox = await self.sandbox_client.claim()

        # Add session label
        await self._label_sandbox(sandbox.name, session_id)

        return sandbox

    async def _find_sandbox_by_session(self, session_id: str) -> Optional[object]:
        """Query K8s for sandbox with session-id label"""
        try:
            result = self.k8s_client.list_namespaced_custom_object(
                group="agentic.k8s.io",
                version="v1alpha1",
                namespace=self.namespace,
                plural="sandboxes",
                label_selector=f"session-id={session_id}"
            )
            items = result.get("items", [])
            return items[0] if items else None
        except Exception as e:
            logger.error(f"Error querying sandboxes: {e}")
            return None

    async def _label_sandbox(self, sandbox_name: str, session_id: str):
        """Add session-id label to sandbox"""
        try:
            self.k8s_client.patch_namespaced_custom_object(
                group="agentic.k8s.io",
                version="v1alpha1",
                namespace=self.namespace,
                plural="sandboxes",
                name=sandbox_name,
                body={
                    "metadata": {
                        "labels": {
                            "session-id": session_id
                        }
                    }
                }
            )
            logger.info(f"Labeled sandbox {sandbox_name} with session-id={session_id}")
        except Exception as e:
            logger.error(f"Error labeling sandbox: {e}")
            raise
```

**Step 4: Run test to verify it passes**

Run: `cd gateway && pytest tests/test_session_manager.py::test_claim_new_sandbox -v`
Expected: PASS

**Step 5: Commit**

```bash
git add gateway/session_manager.py gateway/tests/test_session_manager.py
git commit -m "feat: implement sandbox claim logic with session labeling

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 6: Implement session manager - unclaim logic

**Files:**
- Modify: `gateway/session_manager.py`
- Modify: `gateway/tests/test_session_manager.py`

**Step 1: Write the failing test**

Add to `gateway/tests/test_session_manager.py`:

```python
@pytest.mark.asyncio
async def test_unclaim_sandbox():
    """Test unclaiming a sandbox"""
    mock_client = AsyncMock()
    mock_k8s = MagicMock()

    manager = SessionManager(
        namespace="default",
        template_name="nickel-template",
        k8s_client=mock_k8s,
        sandbox_client=mock_client
    )

    sandbox_name = "sandbox-abc123"
    await manager.unclaim_sandbox(sandbox_name)

    mock_client.unclaim.assert_called_once_with(sandbox_name)
```

**Step 2: Run test to verify it fails**

Run: `cd gateway && pytest tests/test_session_manager.py::test_unclaim_sandbox -v`
Expected: FAIL with "SessionManager has no attribute 'unclaim_sandbox'"

**Step 3: Write minimal implementation**

Add to `gateway/session_manager.py`:

```python
    async def unclaim_sandbox(self, sandbox_name: str):
        """
        Unclaim a sandbox, returning it to the pool or terminating it.
        """
        logger.info(f"Unclaiming sandbox {sandbox_name}")
        try:
            await self.sandbox_client.unclaim(sandbox_name)
        except Exception as e:
            logger.error(f"Error unclaiming sandbox {sandbox_name}: {e}")
            # Retry once after 5s
            await asyncio.sleep(5)
            try:
                await self.sandbox_client.unclaim(sandbox_name)
            except Exception as retry_error:
                logger.error(f"Retry failed for unclaim {sandbox_name}: {retry_error}")
                # Log and continue - K8s will eventually clean up
```

Add import at top:
```python
import asyncio
```

**Step 4: Run test to verify it passes**

Run: `cd gateway && pytest tests/test_session_manager.py::test_unclaim_sandbox -v`
Expected: PASS

**Step 5: Commit**

```bash
git add gateway/session_manager.py gateway/tests/test_session_manager.py
git commit -m "feat: implement sandbox unclaim logic with retry

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 7: Implement CDP discovery

**Files:**
- Modify: `gateway/session_manager.py`
- Modify: `gateway/tests/test_session_manager.py`

**Step 1: Write the failing test**

Add to `gateway/tests/test_session_manager.py`:

```python
import httpx
from unittest.mock import patch


@pytest.mark.asyncio
async def test_discover_cdp_websocket():
    """Test discovering CDP WebSocket URL from sandbox"""
    mock_client = AsyncMock()
    mock_k8s = MagicMock()

    manager = SessionManager(
        namespace="default",
        template_name="nickel-template",
        k8s_client=mock_k8s,
        sandbox_client=mock_client
    )

    # Mock HTTP response from CDP /json endpoint
    mock_response = MagicMock()
    mock_response.json.return_value = [
        {
            "type": "page",
            "webSocketDebuggerUrl": "ws://10.0.0.5:9222/devtools/browser/abc-123"
        }
    ]

    with patch('httpx.AsyncClient.get', return_value=mock_response):
        ws_url = await manager.discover_cdp_websocket("10.0.0.5", 9222)

    assert ws_url == "ws://10.0.0.5:9222/devtools/browser/abc-123"
```

**Step 2: Run test to verify it fails**

Run: `cd gateway && pytest tests/test_session_manager.py::test_discover_cdp_websocket -v`
Expected: FAIL with "SessionManager has no attribute 'discover_cdp_websocket'"

**Step 3: Write minimal implementation**

Add to `gateway/session_manager.py`:

```python
import httpx


    async def discover_cdp_websocket(self, pod_ip: str, cdp_port: int = 9222) -> str:
        """
        Discover CDP WebSocket URL by querying /json endpoint.
        Retries 3 times with 1s delay on failure.
        """
        url = f"http://{pod_ip}:{cdp_port}/json"

        for attempt in range(3):
            try:
                async with httpx.AsyncClient(timeout=5.0) as client:
                    response = await client.get(url)
                    response.raise_for_status()
                    targets = response.json()

                    # Find browser target
                    for target in targets:
                        if target.get("type") == "page":
                            ws_url = target.get("webSocketDebuggerUrl")
                            if ws_url:
                                logger.info(f"Discovered CDP WebSocket: {ws_url}")
                                return ws_url

                    raise ValueError("No CDP WebSocket URL found in /json response")

            except Exception as e:
                logger.warning(f"CDP discovery attempt {attempt + 1}/3 failed: {e}")
                if attempt < 2:
                    await asyncio.sleep(1)
                else:
                    raise Exception(f"Failed to discover CDP WebSocket after 3 attempts: {e}")
```

**Step 4: Run test to verify it passes**

Run: `cd gateway && pytest tests/test_session_manager.py::test_discover_cdp_websocket -v`
Expected: PASS

**Step 5: Commit**

```bash
git add gateway/session_manager.py gateway/tests/test_session_manager.py
git commit -m "feat: implement CDP WebSocket discovery with retry

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 8: Implement WebSocket proxy

**Files:**
- Modify: `gateway/proxy.py`
- Create: `gateway/tests/test_proxy.py`

**Step 1: Write the failing test**

Create `gateway/tests/test_proxy.py`:

```python
import pytest
from unittest.mock import AsyncMock, MagicMock
from proxy import websocket_proxy


@pytest.mark.asyncio
async def test_websocket_proxy_bidirectional():
    """Test bidirectional WebSocket proxying"""
    # Mock client and sandbox WebSockets
    client_ws = AsyncMock()
    sandbox_ws = AsyncMock()

    # Simulate message exchange
    client_ws.recv.side_effect = ["client message 1", "client message 2", asyncio.CancelledError()]
    sandbox_ws.recv.side_effect = ["sandbox message 1", asyncio.CancelledError()]

    # Run proxy (should handle CancelledError gracefully)
    with pytest.raises(asyncio.CancelledError):
        await websocket_proxy(client_ws, sandbox_ws)

    # Verify messages were forwarded
    assert client_ws.send.call_count >= 1
    assert sandbox_ws.send.call_count >= 2
```

**Step 2: Run test to verify it fails**

Run: `cd gateway && pytest tests/test_proxy.py::test_websocket_proxy_bidirectional -v`
Expected: FAIL with "No module named 'proxy'" or "websocket_proxy not defined"

**Step 3: Write minimal implementation**

Modify `gateway/proxy.py`:

```python
"""WebSocket proxy logic for CDP connections"""
import asyncio
import logging
from typing import Any

logger = logging.getLogger(__name__)


async def websocket_proxy(client_ws: Any, sandbox_ws: Any):
    """
    Bidirectional WebSocket proxy between client and sandbox.

    Forwards all messages in both directions until either connection closes.
    """
    async def forward_client_to_sandbox():
        """Forward messages from client to sandbox"""
        try:
            async for message in client_ws.iter_text():
                logger.debug(f"Client -> Sandbox: {message[:100]}...")
                await sandbox_ws.send(message)
        except Exception as e:
            logger.error(f"Error forwarding client -> sandbox: {e}")
            raise

    async def forward_sandbox_to_client():
        """Forward messages from sandbox to client"""
        try:
            async for message in sandbox_ws:
                logger.debug(f"Sandbox -> Client: {message[:100]}...")
                await client_ws.send_text(message)
        except Exception as e:
            logger.error(f"Error forwarding sandbox -> client: {e}")
            raise

    # Run both directions concurrently
    try:
        await asyncio.gather(
            forward_client_to_sandbox(),
            forward_sandbox_to_client()
        )
    except Exception as e:
        logger.info(f"WebSocket proxy ended: {e}")
        raise
    finally:
        # Ensure both connections are closed
        try:
            await client_ws.close()
        except:
            pass
        try:
            await sandbox_ws.close()
        except:
            pass
```

**Step 4: Run test to verify it passes**

Run: `cd gateway && pytest tests/test_proxy.py::test_websocket_proxy_bidirectional -v`
Expected: PASS (may need to adjust test mocking based on actual WebSocket library)

**Step 5: Commit**

```bash
git add gateway/proxy.py gateway/tests/test_proxy.py
git commit -m "feat: implement bidirectional WebSocket proxy

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 9: Implement FastAPI application

**Files:**
- Modify: `gateway/main.py`
- Create: `gateway/config.py`

**Step 1: Write config module**

Create `gateway/config.py`:

```python
"""Configuration management using pydantic-settings"""
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Gateway configuration"""

    # Gateway settings
    host: str = "0.0.0.0"
    port: int = 8080
    log_level: str = "INFO"

    # Kubernetes settings
    namespace: str = "default"
    template_name: str = "nickel-template"

    # CDP settings
    cdp_port: int = 9222

    class Config:
        env_prefix = "GATEWAY_"
        env_file = ".env"


settings = Settings()
```

**Step 2: Write FastAPI application**

Modify `gateway/main.py`:

```python
"""CDP Gateway FastAPI application"""
import logging
from contextlib import asynccontextmanager
from typing import Dict

from fastapi import FastAPI, WebSocket, WebSocketDisconnect, HTTPException
from fastapi.responses import JSONResponse
from kubernetes import client as k8s_client, config as k8s_config
from agentic_sandbox import SandboxClient
import websockets

from config import settings
from session_manager import SessionManager
from proxy import websocket_proxy

# Configure logging
logging.basicConfig(
    level=settings.log_level,
    format='{"time":"%(asctime)s","level":"%(levelname)s","name":"%(name)s","message":"%(message)s"}'
)
logger = logging.getLogger(__name__)

# Active connections tracking
active_sessions: Dict[str, tuple] = {}


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Application startup and shutdown"""
    logger.info("Starting CDP Gateway")

    # Load K8s config
    try:
        k8s_config.load_incluster_config()
        logger.info("Loaded in-cluster K8s config")
    except:
        k8s_config.load_kube_config()
        logger.info("Loaded local K8s config")

    yield

    logger.info("Shutting down CDP Gateway")


app = FastAPI(
    title="CDP Gateway",
    description="Kubernetes-based CDP proxy for agent-sandbox browser containers",
    version="0.1.0",
    lifespan=lifespan
)


@app.get("/health")
async def health():
    """Health check endpoint"""
    try:
        # Quick K8s API check
        k8s_api = k8s_client.CustomObjectsApi()
        k8s_api.get_api_resources("agentic.k8s.io", "v1alpha1")
        return JSONResponse({"status": "healthy"})
    except Exception as e:
        logger.error(f"Health check failed: {e}")
        return JSONResponse(
            {"status": "unhealthy", "error": str(e)},
            status_code=503
        )


@app.websocket("/sessions/{session_id}")
async def session_websocket(websocket: WebSocket, session_id: str):
    """
    WebSocket endpoint for CDP session.

    Claims a sandbox for the session, discovers CDP endpoint,
    and proxies WebSocket traffic bidirectionally.
    """
    await websocket.accept()
    logger.info(f"New connection for session: {session_id}")

    # Initialize clients
    k8s_api = k8s_client.CustomObjectsApi()
    sandbox_client = SandboxClient(
        template_name=settings.template_name,
        namespace=settings.namespace
    )

    session_manager = SessionManager(
        namespace=settings.namespace,
        template_name=settings.template_name,
        k8s_client=k8s_api,
        sandbox_client=sandbox_client
    )

    sandbox = None
    sandbox_ws = None

    try:
        # Claim sandbox
        sandbox = await session_manager.claim_sandbox(session_id)
        logger.info(f"Claimed sandbox {sandbox.name} for session {session_id}")

        # Discover CDP WebSocket URL
        cdp_ws_url = await session_manager.discover_cdp_websocket(
            sandbox.status.pod_ip,
            settings.cdp_port
        )

        # Connect to sandbox CDP endpoint
        sandbox_ws = await websockets.connect(cdp_ws_url)
        logger.info(f"Connected to sandbox CDP: {cdp_ws_url}")

        # Track active session
        active_sessions[session_id] = (websocket, sandbox_ws, sandbox.name)

        # Start proxying
        await websocket_proxy(websocket, sandbox_ws)

    except Exception as e:
        logger.error(f"Error in session {session_id}: {e}")
        await websocket.close(code=1011, reason=str(e))

    finally:
        # Cleanup
        if session_id in active_sessions:
            del active_sessions[session_id]

        if sandbox:
            logger.info(f"Unclaiming sandbox {sandbox.name} for session {session_id}")
            try:
                await session_manager.unclaim_sandbox(sandbox.name)
            except Exception as e:
                logger.error(f"Error unclaiming sandbox: {e}")


@app.get("/sessions")
async def list_sessions():
    """List active sessions"""
    return JSONResponse({
        "active_sessions": list(active_sessions.keys()),
        "count": len(active_sessions)
    })


if __name__ == "__main__":
    import uvicorn
    uvicorn.run(
        "main:app",
        host=settings.host,
        port=settings.port,
        log_level=settings.log_level.lower(),
        reload=True
    )
```

**Step 3: Test manually**

Run:
```bash
cd gateway
source .venv/bin/activate
python main.py
```

Expected: Server starts on http://0.0.0.0:8080

Test health endpoint:
```bash
curl http://localhost:8080/health
```
Expected: `{"status":"healthy"}`

**Step 4: Commit**

```bash
git add gateway/main.py gateway/config.py
git commit -m "feat: implement FastAPI application with session WebSocket endpoint

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Phase 3: Integration & Testing

### Task 10: Create Kubernetes deployment for gateway

**Files:**
- Create: `k8s/gateway-rbac.yaml`
- Create: `k8s/gateway-deployment.yaml`
- Create: `k8s/gateway-service.yaml`

**Step 1: Create RBAC for gateway**

Create `k8s/gateway-rbac.yaml`:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: cdp-gateway
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: cdp-gateway-role
  namespace: default
rules:
- apiGroups: ["agentic.k8s.io"]
  resources: ["sandboxes", "sandboxtemplates"]
  verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: cdp-gateway-rolebinding
  namespace: default
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: cdp-gateway-role
subjects:
- kind: ServiceAccount
  name: cdp-gateway
  namespace: default
```

**Step 2: Create gateway Dockerfile**

Create `gateway/Dockerfile`:

```dockerfile
FROM python:3.13-slim

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY main.py config.py session_manager.py proxy.py ./

# Run as non-root user
RUN useradd -m -u 1000 gateway && chown -R gateway:gateway /app
USER gateway

EXPOSE 8080

CMD ["python", "main.py"]
```

**Step 3: Build and load gateway image**

Run:
```bash
cd gateway
docker build -t cdp-gateway:latest .
kind load docker-image cdp-gateway:latest --name cdp-gateway
```
Expected: Image built and loaded into kind

**Step 4: Create gateway deployment**

Create `k8s/gateway-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cdp-gateway
  namespace: default
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cdp-gateway
  template:
    metadata:
      labels:
        app: cdp-gateway
    spec:
      serviceAccountName: cdp-gateway
      containers:
      - name: gateway
        image: cdp-gateway:latest
        imagePullPolicy: IfNotPresent
        ports:
        - containerPort: 8080
          name: http
          protocol: TCP
        env:
        - name: GATEWAY_LOG_LEVEL
          value: "INFO"
        - name: GATEWAY_NAMESPACE
          valueFrom:
            fieldRef:
              fieldPath: metadata.namespace
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
          limits:
            memory: "256Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 30
        readinessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
```

**Step 5: Create gateway service**

Create `k8s/gateway-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: cdp-gateway
  namespace: default
spec:
  type: NodePort
  selector:
    app: cdp-gateway
  ports:
  - port: 8080
    targetPort: 8080
    nodePort: 30080
    protocol: TCP
    name: http
```

**Step 6: Apply all gateway resources**

Run:
```bash
kubectl apply -f k8s/gateway-rbac.yaml
kubectl apply -f k8s/gateway-deployment.yaml
kubectl apply -f k8s/gateway-service.yaml
```
Expected: All resources created

**Step 7: Verify gateway is running**

Run: `kubectl get pods -l app=cdp-gateway`
Expected: Gateway pod in Running state

**Step 8: Check gateway logs**

Run: `kubectl logs -l app=cdp-gateway --tail=50`
Expected: No errors, "Starting CDP Gateway" message

**Step 9: Commit**

```bash
git add k8s/ gateway/Dockerfile
git commit -m "feat: add Kubernetes deployment for CDP gateway

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 11: End-to-end integration test

**Files:**
- Create: `tests/integration/test_e2e.py`
- Create: `tests/integration/requirements.txt`

**Step 1: Create integration test requirements**

Create `tests/integration/requirements.txt`:

```
websockets==14.1
pytest==8.3.0
pytest-asyncio==0.24.0
```

**Step 2: Write end-to-end test**

Create `tests/integration/test_e2e.py`:

```python
"""End-to-end integration test for CDP gateway"""
import asyncio
import json
import pytest
import websockets
from subprocess import run, PIPE


@pytest.mark.asyncio
async def test_full_session_lifecycle():
    """
    Test complete session lifecycle:
    1. Connect to gateway WebSocket
    2. Send CDP command
    3. Receive CDP response
    4. Disconnect
    5. Verify sandbox is cleaned up
    """
    # Port-forward gateway service
    port_forward = run(
        ["kubectl", "port-forward", "svc/cdp-gateway", "8080:8080"],
        stdout=PIPE,
        stderr=PIPE,
        timeout=5,
        check=False
    )

    await asyncio.sleep(2)  # Wait for port-forward

    session_id = "integration-test-session"
    gateway_url = f"ws://localhost:8080/sessions/{session_id}"

    try:
        # Connect to gateway
        async with websockets.connect(gateway_url) as ws:
            print("✓ Connected to gateway")

            # Send CDP command (Browser.getVersion)
            command = {
                "id": 1,
                "method": "Browser.getVersion",
                "params": {}
            }
            await ws.send(json.dumps(command))
            print("✓ Sent CDP command")

            # Receive response
            response = await asyncio.wait_for(ws.recv(), timeout=10)
            response_data = json.loads(response)
            print(f"✓ Received response: {response_data}")

            assert "result" in response_data or "error" in response_data
            assert response_data.get("id") == 1

        print("✓ WebSocket closed")

    finally:
        # Give time for cleanup
        await asyncio.sleep(5)

        # Verify sandbox was unclaimed
        result = run(
            ["kubectl", "get", "sandboxes", "-l", f"session-id={session_id}"],
            stdout=PIPE,
            stderr=PIPE,
            text=True
        )

        # Should find no sandboxes with this label (cleaned up)
        assert "No resources found" in result.stdout or result.stdout.strip() == ""
        print("✓ Sandbox cleaned up")


@pytest.mark.asyncio
async def test_multiple_concurrent_sessions():
    """Test multiple concurrent sessions"""
    session_ids = ["session-1", "session-2", "session-3"]

    async def test_session(session_id):
        url = f"ws://localhost:8080/sessions/{session_id}"
        async with websockets.connect(url) as ws:
            command = {"id": 1, "method": "Browser.getVersion", "params": {}}
            await ws.send(json.dumps(command))
            response = await asyncio.wait_for(ws.recv(), timeout=10)
            return json.loads(response)

    # Run all sessions concurrently
    results = await asyncio.gather(
        *[test_session(sid) for sid in session_ids]
    )

    assert len(results) == 3
    print("✓ All concurrent sessions succeeded")


if __name__ == "__main__":
    pytest.main([__file__, "-v", "-s"])
```

**Step 3: Set up port forwarding**

In separate terminal:
```bash
kubectl port-forward svc/cdp-gateway 8080:8080
```

**Step 4: Run integration test**

Run:
```bash
cd tests/integration
pip install -r requirements.txt
pytest test_e2e.py::test_full_session_lifecycle -v -s
```

Expected: Test passes, shows CDP version response

**Step 5: Run concurrent sessions test**

Run:
```bash
pytest test_e2e.py::test_multiple_concurrent_sessions -v -s
```

Expected: Test passes, 3 concurrent sessions work

**Step 6: Commit**

```bash
git add tests/integration/
git commit -m "test: add end-to-end integration tests

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

### Task 12: Create documentation and update README

**Files:**
- Modify: `README.md`
- Create: `docs/QUICKSTART.md`

**Step 1: Update main README**

Modify `README.md`:

```markdown
# CDP Gateway

Kubernetes-based gateway that dynamically allocates isolated browser sandboxes and proxies Chrome DevTools Protocol (CDP) WebSocket connections.

## Features

- **Session-based CDP access** via `/sessions/{sessionId}` WebSocket endpoint
- **Warm pool** of 10 ready browser containers for fast session startup
- **Automatic cleanup** - sandboxes unclaimed on disconnect
- **Kubernetes-native** - uses agent-sandbox for orchestration

## Architecture

```
Client → ws://gateway:8080/sessions/{id} → CDP Gateway → nickel Sandbox Pods
```

Built with:
- Python 3.13 + FastAPI
- agent-sandbox (Kubernetes sandbox orchestration)
- nickel (lightweight browser container)

## Quick Start

See [QUICKSTART.md](docs/QUICKSTART.md) for setup instructions.

## Development

See [Design Document](docs/plans/2026-02-15-cdp-gateway-design.md) for architecture details.

See [Implementation Plan](docs/plans/2026-02-15-cdp-gateway.md) for development guide.

## Testing

### Unit Tests
```bash
cd gateway
pytest tests/
```

### Integration Tests
```bash
kubectl port-forward svc/cdp-gateway 8080:8080
cd tests/integration
pytest -v
```

## License

See [LICENSE](LICENSE)
```

**Step 2: Create quickstart guide**

Create `docs/QUICKSTART.md`:

```markdown
# CDP Gateway - Quick Start Guide

## Prerequisites

- Docker
- kind (Kubernetes in Docker)
- Python 3.13+
- kubectl

## Setup

### 1. Create kind cluster

```bash
kind create cluster --name cdp-gateway
```

### 2. Install agent-sandbox controller

```bash
kubectl apply -f https://github.com/kubernetes-sigs/agent-sandbox/releases/download/v0.1.1/manifest.yaml
```

Wait for controller to be ready:
```bash
kubectl wait --for=condition=Ready pod -n agent-sandbox-system -l app=agent-sandbox-controller --timeout=120s
```

### 3. Build and load nickel image

```bash
cd nickel/nickel
docker build -t nickel:latest .
kind load docker-image nickel:latest --name cdp-gateway
```

### 4. Deploy nickel warm pool

```bash
kubectl apply -f k8s/nickel-template.yaml
```

Wait for sandboxes to be ready (may take 2-3 minutes):
```bash
kubectl wait --for=condition=Ready sandbox -l template-name=nickel-template --timeout=300s
```

Verify:
```bash
kubectl get sandboxes
```
Expected: 10 sandboxes in Ready state

### 5. Build and load gateway image

```bash
cd gateway
docker build -t cdp-gateway:latest .
kind load docker-image cdp-gateway:latest --name cdp-gateway
```

### 6. Deploy gateway

```bash
kubectl apply -f k8s/gateway-rbac.yaml
kubectl apply -f k8s/gateway-deployment.yaml
kubectl apply -f k8s/gateway-service.yaml
```

Verify:
```bash
kubectl get pods -l app=cdp-gateway
kubectl logs -l app=cdp-gateway
```

### 7. Access gateway

Port-forward to localhost:
```bash
kubectl port-forward svc/cdp-gateway 8080:8080
```

Test health endpoint:
```bash
curl http://localhost:8080/health
```

## Usage

### Connect with WebSocket client

```bash
# Using wscat
npm install -g wscat
wscat -c ws://localhost:8080/sessions/my-test-session
```

### Send CDP command

Once connected, send JSON CDP command:
```json
{"id": 1, "method": "Browser.getVersion", "params": {}}
```

You should receive a response with browser version info.

### Connect with Chrome DevTools

1. Open Chrome DevTools
2. Go to DevTools → Settings → Experiments → Enable "Protocol Monitor"
3. DevTools → More Tools → Protocol Monitor
4. Use custom target: `ws://localhost:8080/sessions/chrome-session`

## Verify Cleanup

After disconnecting, verify sandbox is unclaimed:

```bash
kubectl get sandboxes -l session-id=my-test-session
```

Should show no resources (sandbox returned to pool).

## Troubleshooting

### Gateway pod not starting

Check logs:
```bash
kubectl logs -l app=cdp-gateway --tail=100
```

### No available sandboxes (503 error)

Check sandbox status:
```bash
kubectl get sandboxes
```

All 10 sandboxes may be claimed. Disconnect other sessions or increase warm pool size in `k8s/nickel-template.yaml`.

### CDP discovery failing

Check nickel pod logs:
```bash
kubectl logs <sandbox-pod-name>
```

Verify nickel is exposing CDP on port 9222.
```

**Step 3: Commit**

```bash
git add README.md docs/QUICKSTART.md
git commit -m "docs: add README and quickstart guide

Co-Authored-By: Claude Sonnet 4.5 <noreply@anthropic.com>"
```

---

## Summary

The implementation is complete with:

✅ **Infrastructure** - kind cluster, agent-sandbox, nickel warm pool
✅ **Gateway Core** - FastAPI app with session management and CDP proxy
✅ **Integration** - Kubernetes deployment with RBAC
✅ **Testing** - Unit tests and end-to-end integration tests
✅ **Documentation** - README, quickstart, design docs

The gateway is ready for testing and can be extended with features like auto-replenishment, reconnection grace period, and production deployment patterns.
