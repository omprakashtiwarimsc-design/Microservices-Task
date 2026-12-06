# Containerized Node.js Microservices Application

This project containerizes four Node.js/Express microservices (User Service, Product Service, Order Service, and Gateway Service) using Docker and orchestrates them over a shared bridge network with Docker Compose.

## Repository Structure

- user-service/Dockerfile
- product-service/Dockerfile
- order-service/Dockerfile
- gateway-service/Dockerfile
- docker-compose.yml
- README.md

## Architecture & Services

| Service | Container Name | Port | Description |
| :--- | :--- | :--- | :--- |
| User Service | user-service | 3000 | Manages user records (/users, /health) |
| Product Service | product-service | 3001 | Manages product catalog (/products, /health) |
| Order Service | order-service | 3002 | Handles order creation and listing (/orders, /health) |
| Gateway Service | gateway-service | 3003 | Single API entry point routing /api/* requests |

## Setup & Running Instructions

1. Clone the repository:
   git clone [https://github.com/omprakashtiwarimsc-design/Microservices-Task.git](https://github.com/omprakashtiwarimsc-design/Microservices-Task.git)
   cd Microservices-Task

2. Build and start all containers:
   docker compose up --build -d

3. Verify running containers:
   docker ps

## Testing the Services

Health Checks:
- curl http://localhost:3000/health
- curl http://localhost:3001/health
- curl http://localhost:3002/health
- curl http://localhost:3003/health

Direct Service Endpoints:
- curl http://localhost:3000/users
- curl http://localhost:3001/products
- curl http://localhost:3002/orders

Gateway Service Endpoints:
- curl http://localhost:3003/api/users
- curl http://localhost:3003/api/products
- curl -X POST http://localhost:3003/api/orders -H "Content-Type: application/json" -d '{"userId": 1, "productId": 1, "quantity": 2}'
- curl http://localhost:3003/api/orders

## Stopping the Application
docker compose down

## Troubleshooting
- Port already in use: Stop any local Node processes running on ports 3000-3003 or run docker compose down before restarting.
- /api/orders returns []: Expected on fresh startup because order-service uses in-memory storage; send a POST request to /api/orders first.
- Gateway returns 500 error: Run docker ps and docker logs <service-name> to ensure all backend services are up on microservices-net.
![Screenshot](<screenshots/Screenshot 2026-12-06 at 4.54.13 PM.png>)

![Screenshot](<screenshots/Screenshot 2026-12-06 at 4.55.01 PM.png>)

![Screenshot](<screenshots/Screenshot 2026-12-06 at 4.55.14 PM.png>)

![Screenshot](<screenshots/Screenshot 2026-12-06 at 4.58.09 PM.png>)

![Screenshot](<screenshots/Screenshot 2026-12-06 at 4.58.22 PM.png>)

![Screenshot](<screenshots/Screenshot 2026-12-06 at 5.25.41 PM.png>)

