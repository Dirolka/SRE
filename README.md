# Mini Online Store

This project is a simple microservices-based online store for a DevOps/SRE university assignment. It uses Node.js with Express for backend services, Nginx for the frontend, PostgreSQL for storing orders, Prometheus for monitoring, Grafana for dashboards, Docker Compose for local orchestration, and Terraform for a basic VM example.

## Project Structure

```text
mini-online-store/
├── frontend/
├── services/
│   ├── auth-service/
│   ├── user-service/
│   ├── product-service/
│   ├── order-service/
│   └── chat-service/
├── monitoring/
│   ├── prometheus/
│   └── grafana/
├── terraform/
├── docker-compose.yml
└── README.md
```

## Simple Explanation of Each Service

- `frontend`: HTML, CSS, and JavaScript page served by Nginx. It supports login/register, users, products, order creation, order history, chat, and visible service status.
- `auth-service`: Mock login and register service. It does not use real authentication, only simple demo endpoints.
- `user-service`: Returns a small list of mock users.
- `product-service`: Returns a small list of mock products.
- `order-service`: Creates and returns orders. It stores orders in PostgreSQL. This is the service used for incident simulation.
- `chat-service`: Stores demo chat messages in memory and exposes chat metrics.
- `postgres`: Database for storing orders.
- `prometheus`: Collects metrics from the backend services.
- `grafana`: Shows dashboards based on Prometheus metrics.
- `terraform`: Minimal infrastructure example for one VM and open ports.

## How to Run

### 1. Start everything

```bash
cd mini-online-store
docker compose up --build
```

### 2. Open the applications

- Frontend: http://localhost
- Prometheus: http://localhost:9090
- Grafana: http://localhost:3000

Grafana login:

- Username: `admin`
- Password: `admin`

## How to Test Endpoints

### Auth Service

```bash
curl http://localhost:3001/health
curl -X POST http://localhost:3001/register -H "Content-Type: application/json" -d '{"username":"student","email":"student@example.com"}'
curl -X POST http://localhost:3001/login -H "Content-Type: application/json" -d '{"username":"student"}'
curl http://localhost:3001/metrics
```

### User Service

```bash
curl http://localhost:3002/health
curl http://localhost:3002/users
curl http://localhost:3002/metrics
```

### Product Service

```bash
curl http://localhost:3003/health
curl http://localhost:3003/products
curl http://localhost:3003/metrics
```

### Order Service

```bash
curl http://localhost:3004/health
curl http://localhost:3004/orders
curl -X POST http://localhost:3004/orders -H "Content-Type: application/json" -d '{"customerName":"Ali","productName":"Laptop","quantity":1}'
curl http://localhost:3004/metrics
```

### Chat Service

```bash
curl http://localhost:3005/health
curl http://localhost:3005/messages
curl -X POST http://localhost:3005/messages -H "Content-Type: application/json" -d '{"from":"Ali","to":"Support","text":"Is the laptop available?"}'
curl http://localhost:3005/metrics
```

## Incident Simulation

This project includes a simple incident simulation using the `order-service`.

### Goal

Break the order service by using the wrong database host, then observe the failure and recovery.

### Step 1. Break the order service

Open `docker-compose.yml` and change:

```yaml
DB_HOST: postgres
```

to:

```yaml
DB_HOST: wrong-postgres
```

### Step 2. Restart only order-service

```bash
docker compose up -d --build order-service
```

### Step 3. Show that order creation fails

```bash
curl -X POST http://localhost:3004/orders -H "Content-Type: application/json" -d '{"customerName":"Ali","productName":"Laptop","quantity":1}'
```

Expected result:

- Order creation returns an error.
- `/health` for order service may show database disconnected.

### Step 4. Check logs

```bash
docker compose logs order-service
```

You should see database connection errors.

### Step 5. Check Prometheus and Grafana

- In Prometheus, open `http://localhost:9090`
- Search `up`
- Search `order_service_failed_orders_total`
- In Grafana, open the dashboard and observe failed order metrics

### Step 6. Fix the problem

Change `DB_HOST` back to:

```yaml
DB_HOST: postgres
```

### Step 7. Restart order-service again

```bash
docker compose up -d --build order-service
```

### Step 8. Confirm recovery

```bash
curl http://localhost:3004/health
curl -X POST http://localhost:3004/orders -H "Content-Type: application/json" -d '{"customerName":"Ali","productName":"Laptop","quantity":1}'
```

Expected result:

- Health becomes normal again.
- Orders can be created successfully.

## What Screenshots to Take for Final PDF

1. Docker containers running with `docker compose ps`
2. Frontend page opened in browser
3. Product list shown in frontend
4. Successful order creation in frontend or terminal
5. `/health` endpoint output for each service
6. Prometheus targets page
7. Grafana dashboard
8. Incident simulation error after wrong `DB_HOST`
9. `order-service` logs showing database problem
10. Recovery after fixing `DB_HOST`

## Assignment 4 Incident Report Template

### Summary

Write a short summary of the incident.

### Impact

Describe which users or functions were affected.

### Severity

Example: low, medium, or high.

### Timeline

- Time incident started
- Time incident was detected
- Time mitigation started
- Time service recovered

### Root Cause

Explain the main technical reason for the incident.

### Mitigation

Explain the temporary action used to reduce the problem.

### Resolution

Explain the final fix.

## Postmortem Analysis Template

### Summary

Short description of what happened.

### Impact

Business or user effect.

### Severity

How serious the incident was.

### Timeline

List important events in order.

### Root Cause

Main cause of the issue.

### Mitigation

What was done first to reduce damage.

### Resolution

What completely fixed the issue.

### Lessons Learned

What the team learned from this incident.

### Action Items

- Add better validation
- Add alerts for service failures
- Improve runbook instructions
- Test configuration changes more carefully

## Terraform Usage

This Terraform setup is intentionally minimal. It creates:

- one VM
- one security group
- open ports for SSH, frontend, Prometheus, and Grafana

Basic commands:

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

Before using it, update `terraform/terraform.tfvars` with your own key pair and AMI if needed.

## Brief Note About Docker Stack

This project is implemented with Docker Compose because it is easier for a student project and local testing. If needed, it could later be deployed with Docker Stack in Docker Swarm mode:

- initialize Swarm with `docker swarm init`
- deploy the stack with `docker stack deploy -c docker-compose.yml mini-store`
- scale services using Swarm commands

For this assignment, Docker Compose is enough and simpler to explain.
