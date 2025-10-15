# OPC UA ➜ InfluxDB Subscriber with Scaling

This project connects to an OPC UA server, subscribes to `ns=2;i=*` variable nodes, applies per-node scaling, logs values to CSV, and writes to InfluxDB.

## Features
- Dynamic node discovery
- Per-node scaling from `dataPoints.txt`
- File logging
- HTTP API for writing to OPC UA nodes
- .env config support
- Graceful cleanup and batching

## Usage
1. Configure `.env`
2. Run:
   ```bash
   npm install
   npm run start
