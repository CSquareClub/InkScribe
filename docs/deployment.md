# InkScribe Deployment Guide

This guide details the procedure for deploying the InkScribe Real-Time Collaborative Writing Engine in production environments.

---

## 1. Architecture Overview

A production-ready InkScribe setup consists of five main components:

1. **Frontend Client**: React + Vite static assets (served via CDN or static web hosting).
2. **API Server**: Express REST API (Node.js runtime environment).
3. **Sync Server**: WebSocket server utilizing `y-websocket` (Node.js runtime with sticky sessions / WebSocket support).
4. **Relational Database**: PostgreSQL for persistent user and document storage.
5. **Cache / Pub-Sub**: Redis to facilitate WebSocket room horizontal scaling and user session cache.

---

## 2. Component Deployment Details

### A. Frontend Client (React)

The frontend is a single-page React app bundled with Vite.

1. **Build Step**:
   ```bash
   cd src/client
   npm install
   npm run build
   ```
   This generates static assets in `src/client/dist`.

2. **Hosting Providers**:
   - **Vercel / Netlify / Cloudflare Pages**: Connect the Git repository and set the root directory to `src/client`.
     - Build Command: `npm run build`
     - Output Directory: `dist`
   - **Nginx / S3**: Copy the content of the `dist/` directory to the server root.

3. **Environment Variables**:
   - `VITE_API_URL`: The public HTTPS URL of your deployed Express API Server.
   - `VITE_WS_URL`: The public WSS URL of your deployed Sync Server (e.g. `wss://sync.example.com`).

---

### B. API Server (Express REST API)

Stateless backend running on Node.js.

1. **Environment Variables Required**:
   - `PORT`: Port the server runs on (e.g. `5000` or assigned by host).
   - `DATABASE_URL`: Connection string for PostgreSQL (e.g., `postgresql://user:pass@host:5432/dbname`).
   - `JWT_SECRET`: A secure random secret string used to sign user access tokens.

2. **Hosting Providers**:
   - **Render (Web Service)** / **Heroku**: Deploy as a Node.js web service.
   - **AWS ECS / DigitalOcean App Platform**: Pull the Docker image containing the backend and run it.

---

### C. Sync Server (WebSocket Server)

Stateful Node.js WebSocket service.

1. **Requirements**:
   - Must support long-lived TCP/WebSocket connections.
   - If using a load balancer, **sticky sessions** or path-based routing (e.g. `/doc/*`) must be configured to ensure clients collaborating on the same document land on the same server instance.

2. **Environment Variables**:
   - `PORT`: WebSocket port (default `6000`).
   - `REDIS_URL` (Optional): Redis connection string used for scaling sync servers horizontally.

3. **Hosting Providers**:
   - **Render**: Deploy as a Web Service. Ensure you do not deploy it as a "Static Site" as it requires active WebSocket support.
   - **DigitalOcean Droplet / AWS EC2**: Run behind Nginx configured with WebSocket upgrade headers.

---

## 3. Database & Cache Services

### A. PostgreSQL (Data Store)
Initialize database schemas by executing the SQL migrations found in [database-schema.md](file:///d:/Projects/InkScribe/InkScribe/docs/database-schema.md).
- **Recommended Hosts**: Supabase, Neon, AWS RDS, or Render PostgreSQL.

### B. Redis (Presence / Pub-Sub)
Required when scaling the WebSocket server beyond a single instance to broadcast document updates and cursor presence states between different sync instances.
- **Recommended Hosts**: Upstash, Redis Labs, or AWS ElastiCache.

---

## 4. Production Checklist

- [ ] HTTPS enabled on REST API endpoints.
- [ ] WSS (Secure WebSockets) enabled on Sync Server endpoints.
- [ ] Database credentials and JWT secrets moved out of configuration files and loaded through secure environment variables.
- [ ] CORS policies on the API and Sync server limited strictly to the production frontend domain.
- [ ] DB connection pooling configured on PG clients.
