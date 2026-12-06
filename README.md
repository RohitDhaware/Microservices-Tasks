\# Dockerized Node.js Microservices



\## 1. Project Overview



This project demonstrates containerization and communication between three Node.js microservices using Docker and Docker Compose.



The application consists of:



\* User Service

\* Product Service

\* Gateway Service



All three services run in separate Docker containers and communicate through a shared Docker bridge network.



\## 2. Services and Ports



| Service         | Port | Purpose                           |

| --------------- | ---: | --------------------------------- |

| User Service    | 3000 | Handles user-related requests     |

| Product Service | 3001 | Handles product-related requests  |

| Gateway Service | 3003 | Routes requests to other services |



\## 3. Technologies Used



\* Node.js

\* Express.js

\* Axios

\* Docker

\* Docker Compose



\## 4. Project Structure



```text

submission/

├── user-service/

│   ├── app.js

│   ├── Dockerfile

│   └── package.json

├── product-service/

│   ├── app.js

│   ├── Dockerfile

│   └── package.json

├── gateway-service/

│   ├── app.js

│   ├── Dockerfile

│   └── package.json

├── docker-compose.yml

├── README.md

└── screenshots/

```



\## 5. How to Run the Application



\### Prerequisites



\* Docker Desktop installed and running.

\* Git installed.



\### Build and Start All Services



Open a terminal in the directory containing `docker-compose.yml` and run:



```bash

docker compose up --build

```



\### Check Running Containers



```bash

docker compose ps

```



\### Stop All Services



```bash

docker compose down

```



\## 6. API Endpoints



\### User Service



\* Health Check: http://localhost:3000/health

\* Get Users: http://localhost:3000/users



\### Product Service



\* Health Check: http://localhost:3001/health

\* Get Products: http://localhost:3001/products



\### Gateway Service



\* Health Check: http://localhost:3003/health

\* Get Users through Gateway: http://localhost:3003/api/users

\* Get Products through Gateway: http://localhost:3003/api/products



\## 7. Docker Networking and Communication



All three services are connected through a shared Docker bridge network named `microservices-network`.



The Gateway Service communicates with the other services using their Docker Compose service names:



\* User Service: `http://user-service:3000`

\* Product Service: `http://product-service:3001`



This allows the containers to communicate without using localhost internally.



\## 8. Screenshots



The `screenshots/` directory contains evidence of:



\* Running Docker containers.

\* User Service API response.

\* Product Service API response.

\* Gateway Service API response.



\## 9. Conclusion



The project successfully demonstrates building and running multiple Node.js microservices as independent Docker containers, configuring inter-service communication, and managing the application using Docker Compose.



