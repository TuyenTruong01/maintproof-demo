# MaintProof — Web3 CMMS for Manufacturing Maintenance

MaintProof is a Web3 CMMS demo for manufacturing factories. It helps factory teams identify assets by QR codes, identify technicians by wallets, create fast repair and preventive maintenance work orders, use AI maintenance agents, and record critical maintenance proof on Avalanche.

## Core Idea

AI assists. Humans approve. Wallets sign. Avalanche proves.

## Problem

Many manufacturing factories still manage maintenance with paper forms, spreadsheets, fragmented tools, or siloed systems. This makes it difficult to verify who reported an issue, who repaired it, who approved it, and whether important maintenance history has been changed.

## Solution

MaintProof provides a QR-first CMMS workflow:

- Operators scan asset QR codes to report issues quickly.
- The system automatically fills plant, system, line, asset, timestamp, and reporter information.
- Technicians use wallets as digital identities.
- Managers approve important maintenance actions.
- Avalanche records cryptographic proof for critical events.
- Supabase stores detailed operational data.
- AI Agents support document lookup, troubleshooting, plant insights, and preventive maintenance planning.

## Key Features

### QR-first Issue Reporting

Operators only scan a QR code and describe the issue. MaintProof automatically fills asset, location, timestamp, and reporter information.

### Maintenance Work Orders

MaintProof supports both:

- Corrective maintenance work orders created from QR-based issue reports.
- Preventive maintenance work orders created from scheduled maintenance plans.

### Wallet-based Technician Identity

Technicians and managers are identified by wallets. Each wallet is linked to an employee profile and role.

### Avalanche Proof

MaintProof does not store sensitive factory data directly on-chain. It only records cryptographic proof/hash of important maintenance events on Avalanche.

### AI Maintenance Agents

MaintProof includes AI Agent concepts for:

- Asset knowledge lookup
- Troubleshooting support
- Plant insight analysis
- Corporate-level analysis
- Preventive maintenance planning

## Demo Pages

- Dashboard
- Scan QR / Report Issue
- Plants
- Locations
- Assets
- Work Orders
- Maintenance Plan
- Downtime
- Spare Parts
- Employees & Wallets
- Proof Center
- AI Agents
- Admin Center
- Reports
- Settings

## Access Flow

On desktop, users open the MaintProof web link.

On phones or tablets, users can scan QR codes placed in:

- Control rooms
- Factory notice boards
- Production areas
- Machine areas
- Asset bodies
- Maintenance rooms
- Spare parts warehouses

After opening the app:

1. The user connects a wallet.
2. MaintProof checks the wallet against the employee whitelist.
3. The system identifies the employee and role.
4. The user enters the correct role-based workspace.

## Role Concept

The Operator role has the least permissions.

Operators can:

- Scan QR codes
- Report issues
- Upload photos/videos
- View reported issue status
- View basic asset information

Operators cannot:

- Edit master data
- Assign technicians
- Approve work orders
- Close work orders
- Record blockchain proof
- Change roles or wallets

## Technology Stack

Current demo:

- React
- Vite
- Mock data
- Frontend-only prototype

Planned integrations:

- Supabase database
- Supabase Storage
- Wallet connection
- Avalanche Fuji proof contract
- AI Agent integration

## Roadmap

### Phase 1 — Frontend Demo

Build a full UI demo with mock data.

### Phase 2 — Supabase Integration

Connect data tables for plants, locations, assets, employees, wallets, work orders, downtime, spare parts, and maintenance proofs.

### Phase 3 — Avalanche Proof

Record hashes/proofs for important events such as technician completion, manager approval, downtime confirmation, wallet assignment, and wallet revocation.

### Phase 4 — AI Agents

Add AI Agents for asset knowledge lookup, troubleshooting support, plant insights, corporate insights, and preventive maintenance planning.

### Phase 5 — Enterprise Expansion

Support multiple companies, multiple plants, role-based access, reports, notifications, and offline/PWA workflows.

## Important Note

This is currently a frontend demo for grant submission and product validation. Blockchain, Supabase, and AI integrations are planned for the next development phases.