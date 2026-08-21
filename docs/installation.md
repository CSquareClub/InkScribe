# InkScribe Installation & Setup Guide

This guide walks you through the step-by-step process of installing and running the InkScribe project locally on your machine for development and testing.

---

## Prerequisites

Before starting, ensure you have the following installed:
1. **Node.js** (v18.x or later)
2. **npm** (v9.x or later)
3. **Docker & Docker Compose** (Optional, required for PostgreSQL & Redis database setup)

---

## 1. Clone the Repository

Clone the project from GitHub and navigate to the root directory:
```bash
git clone https://github.com/madhu2007-offical/InkScribe.git
cd InkScribe
```

---

## 2. Set Up the Databases

### Option A: Using Docker Compose (Recommended)
If you have Docker installed, you can start PostgreSQL and Redis instantly:
```bash
docker-compose up -d
```
This runs:
- **PostgreSQL** on port `5432`
- **Redis** on port `6379`

### Option B: Using In-Memory Fallback
If you do not have Docker or PostgreSQL installed, you don't need to do any database setup. The API server has a built-in **In-Memory Database Simulation mode** that will automatically activate if it fails to connect to PostgreSQL.

---

## 3. Install Dependencies & Run Components

InkScribe is split into three main directories under `src/`:

### A. API Server (Express Backend)
1. Navigate to the directory:
   ```bash
   cd src/api-server
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the API server:
   ```bash
   npm start
   ```
   The API server will listen on port **`5000`**.

---

### B. Sync Server (WebSocket server)
1. Open a new terminal and navigate to the directory:
   ```bash
   cd src/sync-server
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the sync server:
   ```bash
   npm start
   ```
   The Sync server will listen on port **`6000`**.

---

### C. Client Application (React Frontend)
1. Open a new terminal and navigate to the directory:
   ```bash
   cd src/client
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   The application will be accessible at **`http://localhost:5173`** (or another port printed in your terminal).

---

## 4. Verifying the Installation

To verify that your installation is working correctly, you can run the automated verification test suites:

### API Server Verification:
```bash
cd src/api-server
node test-auth-docs.js
```

### Sync Server Verification:
```bash
cd src/sync-server
node test-sync.js
```
Both tests should output `🎉 SUCCESSFUL! 🎉`.
