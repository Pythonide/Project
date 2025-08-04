# Node.js Monorepo: Multi-Server System

This project contains 6 Express.js servers: Network, Storage, Backup, Endpoint, Windows, and IAM. Each server is in its own folder under `servers/`. The IAM server manages user authentication and roles. The system is prepared for future frontend integration.

## Structure
- `servers/Network` - Network server
- `servers/Storage` - Storage server
- `servers/Backup` - Backup server
- `servers/Endpoint` - Endpoint server
- `servers/Windows` - Windows server
- `servers/IAM` - Identity & Access Management server

## Getting Started
1. Install dependencies in each server folder:
   ```sh
   cd servers/<ServerName>
   npm install
   ```
2. Start each server:
   ```sh
   npm start
   ```

## IAM Server
- Stores 6 user accounts, each with a role matching a server.
- Only the IAM user can access the IAM server, and so on.

## Next Steps
- Implement Express.js servers in each folder.
- Add generic data endpoints and health checks.
- Prepare for frontend integration (login, dashboard, etc.).
