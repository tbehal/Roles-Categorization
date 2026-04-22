# Roles Categorization

Role-based access control (RBAC) matrix defining which features each user role can access across the platform.

## Overview

This repo contains the canonical mapping of **user roles** to **feature permissions**. It serves as the single source of truth for access control decisions across frontend and backend.

## File

- [`roles_permissions.csv`](./roles_permissions.csv) — permissions matrix (8 roles × 10 features)

## Roles

| Role | Description |
|---|---|
| **Admin** | Standard administrative access |
| **Super Admin** | Full access to all features |
| **Instructor** | Teaching staff — limited to schedule and project creation |
| **Director** | Leadership — analytics & performance focus |
| **Remote** | Remote staff — scheduling and dashboard access |
| **Trainee** | No default access (read-only observer) |
| **Frontdesk** | Reception/ops — locker and dashboard management |
| **Developers** | Technical team — near-full access for testing/support |

## Features

| Column | Description |
|---|---|
| `Schedule` | View/manage scheduling module |
| `Workcheck Analytics` | Access to workcheck analytics dashboard |
| `Instructor Performance` | Instructor performance metrics |
| `Lockers` | Locker assignment & management |
| `Lockers Analytics` | Locker usage analytics |
| `Mocks Dashboard` | Mock exam dashboard |
| `Trainee Dashboard` | Trainee-facing dashboard |
| `Student History (Seating)` | Seating history per student |
| `Analytics (Seating)` | Aggregate seating analytics |
| `Creating Projects` | Permission to create new projects |

## Permissions Matrix

| Roles | Schedule | Workcheck Analytics | Instructor Performance | Lockers | Lockers Analytics | Mocks Dashboard | Trainee Dashboard | Student History (Seating) | Analytics (Seating) | Creating Projects |
|---|---|---|---|---|---|---|---|---|---|---|
| Admin | TRUE | FALSE | FALSE | TRUE | FALSE | TRUE | TRUE | TRUE | FALSE | FALSE |
| Super Admin | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE |
| Instructor | TRUE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | TRUE |
| Director | FALSE | TRUE | TRUE | FALSE | FALSE | FALSE | FALSE | TRUE | TRUE | FALSE |
| Remote | TRUE | FALSE | FALSE | FALSE | FALSE | TRUE | TRUE | FALSE | FALSE | FALSE |
| Trainee | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE | FALSE |
| Frontdesk | FALSE | FALSE | FALSE | TRUE | TRUE | TRUE | TRUE | TRUE | FALSE | FALSE |
| Developers | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | TRUE | FALSE |

## Usage

Open `roles_permissions.csv` in Excel, Google Sheets, or import directly into your application's RBAC configuration.

### Programmatic access

```python
import csv

with open('roles_permissions.csv') as f:
    reader = csv.DictReader(f)
    permissions = {row['Roles']: {k: v == 'TRUE' for k, v in row.items() if k != 'Roles'} for row in reader}

# Check access
if permissions['Admin']['Lockers']:
    print("Admin can access Lockers")
```

```javascript
// Node.js
const fs = require('fs');
const csv = fs.readFileSync('roles_permissions.csv', 'utf-8').trim().split('\n');
const headers = csv[0].split(',');
const permissions = Object.fromEntries(
  csv.slice(1).map(line => {
    const cells = line.split(',');
    return [cells[0], Object.fromEntries(headers.slice(1).map((h, i) => [h, cells[i + 1] === 'TRUE']))];
  })
);
```

## Maintenance

When updating permissions:

1. Edit `roles_permissions.csv` directly
2. Update the matrix in this README to match
3. Commit with a clear message describing which role/feature changed and why
4. Notify downstream consumers (frontend/backend teams) before merging
