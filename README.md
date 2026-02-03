# CMPE 273 – Week 1 Lab 1

## Tiny Distributed System (Python HTTP)

A simple two-service distributed system demonstrating inter-service communication, request logging, timeouts, and graceful failure handling.

---

## Architecture Overview

**Service A (Echo API)** runs on `localhost:8080`

-   `GET /health` → `{"status":"ok"}`
-   `GET /echo?msg=hello` → `{"echo":"hello"}`
-   Logs: service name, endpoint, status, and latency

**Service B (Client)** runs on `localhost:8081`

-   `GET /health` → `{"status":"ok"}`
-   `GET /call-echo?msg=hello` → calls Service A's `/echo` endpoint and returns combined response
-   Logs: service name, endpoint, status, and latency
-   Implements 1-second timeout when calling Service A
-   Returns HTTP 503 if Service A is unavailable

---

## How to Run Locally

### Prerequisites

-   Python 3.10+
-   Git
-   Windows PowerShell or Command Prompt

### Start Service A (Provider) – Terminal 1

```powershell
cd python-http\service-a
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
py app.py
```

Service A runs on `http://127.0.0.1:8080`

### Start Service B (Consumer) – Terminal 2

```powershell
cd python-http\service-b
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
py app.py
```

Service B runs on `http://127.0.0.1:8081`

---

## Testing

### Success Case – Both Services Running

In a third terminal, run:

```powershell
curl "http://127.0.0.1:8081/call-echo?msg=hello"
```

**Expected Response (HTTP 200):**

```json
{
    "service_b": "ok",
    "service_a": {
        "echo": "hello"
    }
}
```

**Service Logs:**

Service A logs:

```
2025-02-03 10:15:23,456 service=A endpoint=/echo status=ok latency_ms=2
```

Service B logs:

```
2025-02-03 10:15:23,457 service=B endpoint=/call-echo status=ok latency_ms=3
```

**Screenshot:**

![Success Case](docs/success.png)

### Failure Case – Service A Stopped

1. Stop Service A by pressing `Ctrl+C` in Terminal 1
2. Run the same request:

```powershell
curl "http://127.0.0.1:8081/call-echo?msg=hello"
```

**Expected Response (HTTP 503):**

```json
{
    "service_b": "ok",
    "service_a": "unavailable",
    "error": "HTTPConnectionError: ..."
}
```

**Service B Log:**

```
2025-02-03 10:15:45,123 service=B endpoint=/call-echo status=error error="[Errno 10061] No connection could be made because the target machine actively refused it" latency_ms=5
```

Service B gracefully handles the failure and returns a clear error response to the client.

**Screenshot:**

![Failure Case](docs/failure.png)

---

## What Makes This Distributed?

Two services run independently on different ports and communicate over HTTP, just like real services on different machines. Service B doesn't crash when Service A goes down—it simply returns an error after a 1-second timeout. Each service logs what's happening so we can monitor and debug issues. This is the core of distributed systems: independent pieces that can fail separately without taking down the whole system.

---

## Conclusion

This lab demonstrates the fundamentals of building resilient distributed systems. By implementing timeouts, graceful error handling, and structured logging, we've created a system where Service B remains operational even when Service A fails. Run the success and failure cases to see how real distributed systems handle network failures and maintain partial service availability.
