# MockServer – Desktop GUI Mock Server for API Testing

**MockServer** is a free, cross-platform desktop application that lets developers create local HTTP mock servers with a graphical interface. It helps test frontend apps, mobile apps, and backend integrations without needing a real API.

Run lightweight **mock servers** on your machine so you can develop and test clients without hitting a real backend. Need a **dummy server** or standalone HTTP endpoint? Mock Server lets you define routes, status codes, headers, cookies, and delays—then start and stop servers from a simple GUI.

---

## Table of contents

- [About Mock Server](#about-mock-server)
- [Why a dedicated mock server](#why-a-dedicated-mock-server)
- [Who is this for?](#who-is-this-for)
- [Quick start](#quick-start)
- [What you can mock](#what-you-can-mock)
- [Use Cases](#use-cases)
- [Features](#features)
- [Download](#download)
- [FAQ](#faq)

---

## About Mock Server

The **Mock Server** application helps you test software locally by creating servers that imitate a real API. You can run **multiple mock servers on different ports** at the same time. Servers are grouped into **collections**; you can **export** a collection and share it with teammates so everyone uses the same **dummy server** definitions—useful for collaboration and consistent integration tests.

The embedded HTTP layer is based on `com.sun.net.httpserver.HttpServer`. For details on that API, see the Java documentation [here](https://docs.oracle.com/javase/8/docs/jre/api/net/httpserver/spec/com/sun/net/httpserver/HttpServer.html).

---

## Why a dedicated mock server

Mock Server is a standalone desktop app for running local HTTP mocks. It is not a request client. You do not need a collection of saved API examples or an OpenAPI spec to start. Create a server, set method + path + status + body + port, click Start, and point your app at:

http://localhost:8080/your-endpoint

No cloud host, no account, no CLI.

---

## Who is this for?

- Developers who want a **local mock server** or **dummy server** for HTTP testing  
- Teams that need **shareable mock API** configurations (export/import)  
- Anyone building or testing clients against **custom endpoints**, **status codes**, **headers**, and **cookies** without deploying infrastructure  

---

## Quick start

1. Download the Windows installer from [**Releases**](https://github.com/Kazitanvirazad/mock-server/releases), install and open Mock Server.(macOS release is planned)
2. Create a collection, then create a server (name + port required).
3. Click **Start Server**.
4. Call it from a browser, mobile app, or curl:

curl -i http://localhost:8080/

You should get the status, headers, cookies, and body you configured. Optional delay (ms) simulates a slow backend.

---

## What you can mock

- REST-style HTTP endpoints (GET, POST, and other methods you configure)
- Custom status codes (200, 404, 500, …)
- Response headers and cookies
- JSON, XML, text, or binary bodies
- Artificial latency
- Several mock servers on different ports at once

---

## Use Cases

- Frontend development without backend ready
- Mobile app API simulation
- QA testing responses
- Local REST API mocking
- Demo environments

---

## Features

| Topic | What you get |
|--------|----------------|
| **Mock server** setup | Name, port, path, method, HTTP status, delay, body |
| **Dummy server** workflows | Start/stop per server or manage all active servers in one view |
| **Organization** | Collections to group mock servers |
| **Collaboration** | Export/import collections (JSON) for backup and sharing |
| **Platform** | Desktop GUI (JavaFX); Available for Windows. macOS release is planned |

- GUI based mock server
- Local REST API mocking
- Local HTTP endpoints
- Custom JSON/XML/Text/Binary responses
- Request inspection
- Frontend/backend/mobile testing
- JavaFX desktop tool

---

## Download

Currently available for **Windows**. A **macOS** release is planned.

- [**Windows**](https://github.com/Kazitanvirazad/mock-server/releases)

---

## FAQ

### What is a mock server?

A **mock server** is a local or test HTTP server that returns predefined responses so you can develop and test clients without a real backend. **Mock Server** (this app) is a desktop tool to configure and run such servers on your machine.

### What is a dummy server?

A **dummy server** is another name for a simple standalone server used in testing. In this project, **Mock Server** acts as a **dummy server** you configure with endpoints, status codes, headers, and cookies.

### Is Mock Server the same as a production API?

No. **Mock Server** is for **local testing** and **integration tests**. It does not replace a real API in production.

### Can I run multiple mock servers at once?

Yes. You can run **multiple mock servers on multiple ports** in parallel, organized by collections.

### How do I share mock server configs with my team?

Use **File → Export Collections** to export JSON, then **File → Import Collections** on another machine. That way teammates can reuse the same **mock server** definitions.

### Which platforms are supported?

**Windows** builds are available. **macOS** support is planned.
---

*Repository: open-source **Mock Server** — JavaFX GUI for **local mock servers** and **dummy server** testing.*