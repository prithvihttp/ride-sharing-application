# Ride Sharing Application 🚕🚀

A microservices-based ride-sharing application built with **Java**, **Spring Boot**, **Apache Kafka**, **Redis**, **MySQL**, and **Docker**.

The application handles **driver location tracking, nearby driver search, rider-driver matching, ride acceptance, ride lifecycle management, and driver availability**.

---

## 🏗️ Architecture

The application follows a **microservices architecture** where different services are responsible for location management, driver matching, and ride management.

### Core Services

* **Location Service** — Manages real-time driver location updates.
* **Matching Service** — Finds nearby available drivers and handles rider-driver matching.
* **Ride Service** — Manages the complete ride lifecycle.
* **Redis** — Stores driver locations and performs nearby-driver geospatial searches.
* **Kafka** — Provides event-driven communication between services.
* **MySQL** — Stores persistent ride and application data.
* **ZooKeeper** — Coordinates Kafka in the current Docker setup.

---

## ✨ Features

* **Real-Time Driver Location**: Drivers can continuously update their current latitude and longitude.
* **Nearby Driver Search**: Finds available drivers close to the rider using Redis geospatial capabilities.
* **Rider-Driver Matching**: Matches ride requests with suitable nearby drivers.
* **Ride Acceptance**: Drivers can accept ride requests.
* **Ride Lifecycle Management**: Supports ride states from request to completion.
* **Driver Availability**: Drivers can go online or offline.
* **Event-Driven Communication**: Kafka is used for asynchronous communication between services.
* **Persistent Data Storage**: MySQL is used for storing ride-related data.
* **Dockerized Infrastructure**: Redis, MySQL, Kafka, and ZooKeeper can be started using Docker Compose.

---

## 🛠️ Tech Stack

* **Programming Language**: Java
* **Backend Framework**: Spring Boot
* **Architecture**: Microservices
* **Message Broker**: Apache Kafka
* **Caching & Geospatial Storage**: Redis
* **Database**: MySQL 8.0
* **Containerization**: Docker & Docker Compose
* **Kafka Coordination**: Apache ZooKeeper
* **Build Tool**: Maven

---

## 📍 Driver Location Tracking

The **Location Service** is responsible for receiving and managing driver location updates.

Driver location is represented using geographical coordinates:

```text
Latitude
Longitude
Driver ID
```

The current driver location is stored in Redis so that the system can quickly determine which drivers are close to a rider.

<img width="1000" alt="Driver Location" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Driver_location.png" />

---

## 🗺️ Nearby Driver Search

When a rider requests a ride, the application searches for available drivers near the rider's current location.

Redis geospatial operations allow the system to efficiently find drivers within a specified geographical radius.

<img width="1000" alt="Nearby Driver Location" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Nearby_Driver_location.png" />

---

## 🔎 Rider Requested Matching

After requesting a ride, the rider enters the **matching** stage.

The Matching Service uses the available driver-location information to find a suitable driver for the ride request.

<img width="1000" alt="Rider Requested Matching" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Rider_requested_matching.png" />

---

## ✅ Ride Accepted

Once a suitable driver is found, the driver can accept the ride request.

The ride then moves into the **ACCEPTED** state and the rider is associated with the selected driver.

<img width="1000" alt="Ride Accepted" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Ride_Accepted.png" />

---

## 🚘 Ride Started

After the driver reaches the rider and starts the journey, the ride moves into the **STARTED** state.

The Ride Service manages this transition as part of the ride lifecycle.

<img width="1000" alt="Ride Started" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Ride_Started.png" />

---

## 🏁 Ride Completed

Once the rider reaches the destination, the driver completes the ride.

The ride is then moved into the **COMPLETED** state and the final ride information can be persisted in MySQL.

<img width="1000" alt="Ride Completed" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/ride_completed.png" />

---

## 📴 Driver Offline

Drivers can change their availability and go offline.

Once a driver is offline, the driver should no longer be considered available for new ride requests.

<img width="1000" alt="Driver Offline" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Driver_Offline.png" />

---

## 🔄 Ride Lifecycle

The complete ride flow is:

```text
Driver Online
      ↓
Driver Location Updated
      ↓
Nearby Drivers Found
      ↓
Rider Requests Ride
      ↓
Driver Matching
      ↓
Ride Accepted
      ↓
Ride Started
      ↓
Ride Completed
      ↓
Driver Offline
```

---

## 🔥 Kafka Event-Driven Communication

**Apache Kafka** is used for communication between microservices.

Instead of tightly coupling services through direct synchronous communication, important ride events can be published through Kafka.

For example:

```text
Rider Requests Ride
        ↓
     Kafka Event
        ↓
 Matching Service
        ↓
 Driver Selected
        ↓
     Kafka Event
        ↓
    Ride Service
```

This approach allows services to communicate asynchronously and makes the architecture easier to scale.

---

## ⚡ Redis Geospatial Storage

Redis is a key component of the application's real-time location system.

Driver coordinates are stored in Redis, allowing the application to perform fast geographical searches.

```text
Driver
  ↓
Latitude + Longitude
  ↓
Location Service
  ↓
Redis GEO
  ↓
Nearby Driver Search
  ↓
Matching Service
```

Redis is particularly useful here because driver locations change frequently and nearby-driver searches need to be fast.

---

## 🗄️ MySQL Persistence

MySQL is used for persistent application and ride data.

The Docker configuration creates a MySQL 8.0 container with the `ride_db` database and a persistent Docker volume.

```text
MySQL
  ↓
ride_db
  ↓
Persistent Ride Data
```

---

## 🐳 Docker Infrastructure

The project includes a `docker-compose.yml` file for running the infrastructure locally.

The Docker environment contains:

| Service   |   Port | Purpose                             |
| --------- | -----: | ----------------------------------- |
| Redis     | `6379` | Driver location & geospatial search |
| MySQL     | `3306` | Persistent ride data                |
| ZooKeeper | `2181` | Kafka coordination                  |
| Kafka     | `9092` | Event streaming                     |

All infrastructure services communicate through the `rideshare-network` Docker network.

---

## ⚡ Running the Infrastructure

Start Redis, MySQL, ZooKeeper, and Kafka:

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

Stop the infrastructure:

```bash
docker compose down
```

---

## 📂 Project Structure

```text
ride-sharing-application/
│
├── Folder/
│   ├── Driver_location.png
│   ├── Nearby_Driver_location.png
│   ├── Rider_requested_matching.png
│   ├── Ride_Accepted.png
│   ├── Ride_Started.png
│   ├── ride_completed.png
│   └── Driver_Offline.png
│
├── location-service/
│
├── matching-service/
│
├── ride-service/
│
├── docker-compose.yml
│
└── README.md
```

---

## 📸 Application Workflow

### 1. Driver Location

<img width="1000" alt="Driver Location" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Driver_location.png" />

### 2. Nearby Driver Location

<img width="1000" alt="Nearby Driver Location" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Nearby_Driver_location.png" />

### 3. Rider Requested Matching

<img width="1000" alt="Rider Requested Matching" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Rider_requested_matching.png" />

### 4. Ride Accepted

<img width="1000" alt="Ride Accepted" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Ride_Accepted.png" />

### 5. Ride Started

<img width="1000" alt="Ride Started" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Ride_Started.png" />

### 6. Ride Completed

<img width="1000" alt="Ride Completed" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/ride_completed.png" />

### 7. Driver Offline

<img width="1000" alt="Driver Offline" src="https://github.com/prithvihttp/ride-sharing-application/blob/main/Folder/Driver_Offline.png" />

---

## 🎯 Project Objective

The main objective of this project is to demonstrate how a real-world ride-sharing platform can be designed using **microservices and event-driven architecture**.

The project combines:

* **Spring Boot** for backend services
* **Kafka** for asynchronous event communication
* **Redis** for real-time location and nearby-driver searches
* **MySQL** for persistent data
* **Docker** for infrastructure management

This architecture provides a foundation that can be extended with features such as authentication, payments, notifications, trip pricing, driver ratings, and real-time tracking.

---

## 👨‍💻 Author

**prithvihttp**

GitHub: https://github.com/prithvihttp/ride-sharing-application

---

⭐ If you find this project useful, consider giving it a star!
