# MongoDB Sharding & Distributed Performance Lab

A Docker-based distributed MongoDB laboratory project demonstrating **replica sets, horizontal sharding, MongoDB routing, automated cluster initialization, and performance benchmarking**.

The project compares a single MongoDB instance against a distributed MongoDB architecture conceptually, while providing an automated Docker environment for deploying and testing a sharded cluster.

## Overview

Modern data-intensive applications can outgrow the resources of a single database server. MongoDB provides horizontal scaling through **sharding**, while replica sets provide **redundancy and high availability**.

This project builds a local Docker-based MongoDB sharded architecture consisting of:

* A 3-node Config Server Replica Set
* Two 3-node Shard Replica Sets
* A `mongos` query router
* Python-based automated cluster initialization
* A single-node MongoDB baseline
* A synthetic workload of 100,000 documents
* Insert, read, update, and aggregation performance tests

The project is designed as a hands-on demonstration of distributed database architecture rather than a production deployment.

---

## Architecture

### Sharded Cluster

```text
                         Application / Benchmark
                                  |
                                  v
                            Mongos Router
                            Port 27017
                                  |
                     +------------+------------+
                     |                         |
                     v                         v
              Shard A Replica Set       Shard B Replica Set
              +------+------+            +------+------+
              |      |      |            |      |      |
             A1     A2     A3           B1     B2     B3
              |      |      |            |      |      |
              +------+------+            +------+------+
                     |
                     |
              Config Server Replica Set
              +------+------+ 
              |      |      |
             cfg1   cfg2   cfg3
```

### Components

| Component                 | Nodes | Purpose                                            |
| ------------------------- | ----: | -------------------------------------------------- |
| Config Server Replica Set |     3 | Stores cluster metadata                            |
| Shard A Replica Set       |     3 | Stores a portion of sharded data                   |
| Shard B Replica Set       |     3 | Stores a portion of sharded data                   |
| `mongos`                  |     1 | Routes client operations to the appropriate shards |
| Python initializer        |     1 | Automates cluster configuration and benchmarking   |
| Single MongoDB            |     1 | Provides a performance baseline                    |

Each MongoDB service runs inside Docker using the official MongoDB 4.4 image.

---

## Sharding Configuration

The benchmark database is:

```text
analyticsDB
```

The collection being tested is:

```text
analyticsDB.events
```

The collection is configured with a **hashed shard key**:

```text
{ userId: "hashed" }
```

Using a hashed shard key helps distribute documents based on the hashed `userId` value across the available shards.

The cluster initialization script automatically:

1. Initializes the Config Server Replica Set.
2. Initializes Shard A's Replica Set.
3. Initializes Shard B's Replica Set.
4. Waits for primary election.
5. Connects to the `mongos` router.
6. Adds both shard replica sets to the cluster.
7. Enables sharding for `analyticsDB`.
8. Shards `analyticsDB.events` using the hashed `userId` key.
9. Executes the benchmark workload.

---

## Workload

The benchmark generates a synthetic event dataset representing activity in an analytics or e-commerce-style application.

Each document contains fields such as:

```text
userId
eventType
timestamp
value
sessionId
metadata
```

Example event categories include:

* `click`
* `view`
* `purchase`
* `search`
* `cart_add`

The generated dataset contains:

**100,000 documents**

The benchmark performs four operations:

### 1. Insert Test

Inserts 100,000 documents in batches of 1,000.

Measures:

* Total execution time
* Insert throughput
* Number of documents inserted

### 2. Read Test

Executes 10,000 targeted queries using `userId`.

Measures:

* Query execution time
* Queries per second (QPS)
* Average query latency

### 3. Update Test

Executes 10,000 updates against randomly selected users.

Measures:

* Total execution time
* Update operations per second

### 4. Aggregation Test

Runs an aggregation pipeline grouping events by:

```text
eventType × device
```

The aggregation calculates:

* Event count
* Average value
* Total value

The results are sorted and limited to the top 20 groups.

---

## Single-Node Baseline

The project also includes a separate Docker Compose configuration for running MongoDB as a single `mongod` instance.

The recorded baseline benchmark produced the following results:

| Operation   |           Result |      Time |
| ----------- | ---------------: | --------: |
| Insert      |   49,871 ops/sec |  2.01 sec |
| Read        |  141 queries/sec | 70.97 sec |
| Update      |      496 ops/sec | 20.16 sec |
| Aggregation | 353,466 docs/sec |  0.28 sec |

The baseline demonstrates the workload characteristics of a single MongoDB instance and provides a reference point for future cluster benchmarking.

> **Note:** Benchmark results are environment-dependent and should be treated as experimental measurements rather than production capacity figures.

---

## Project Structure

```text
mongodb-lab/
├── README.md
├── .gitignore
├── requirements.txt
├── docker-compose.cluster.yml
├── docker-compose.single.yml
├── single_results.txt
└── scripts/
    ├── init_cluster.py
    └── init_single.py
```

### Key Files

**`docker-compose.cluster.yml`**

Defines the distributed MongoDB environment containing:

* 3 Config Server nodes
* 3 Shard A nodes
* 3 Shard B nodes
* 1 `mongos` router
* 1 Python initialization container

**`docker-compose.single.yml`**

Defines the single-node MongoDB baseline environment.

**`scripts/init_cluster.py`**

Automates replica-set initialization, shard registration, database sharding, data generation, and cluster benchmark operations.

**`scripts/init_single.py`**

Initializes the single MongoDB instance and executes the baseline benchmark.

**`single_results.txt`**

Contains the recorded output of the single-node benchmark.

---

## Technologies

* **MongoDB 4.4** — Distributed document database
* **Docker** — Containerized deployment
* **Docker Compose** — Multi-container orchestration
* **Python 3.11** — Automation and benchmarking
* **PyMongo 4.15.5** — MongoDB Python driver
* **MongoDB Replica Sets** — Redundancy and high availability
* **MongoDB Sharding** — Horizontal data distribution
* **Mongos** — Distributed query routing

---

## Running the Project

### Prerequisites

Install:

* Docker
* Docker Compose
* Git

The Python benchmark dependency is specified in:

```text
requirements.txt
```

The benchmark itself runs inside a Python Docker container, so a local Python installation is not required for the Docker workflow.

### Run the Single-Node Baseline

From the project directory:

```bash
docker compose -f docker-compose.single.yml up --build
```

The initialization container automatically:

1. Starts MongoDB.
2. Waits for MongoDB to become healthy.
3. Installs PyMongo.
4. Runs `init_single.py`.
5. Executes the benchmark.

### Run the Sharded Cluster

Start the distributed environment with:

```bash
docker compose -f docker-compose.cluster.yml up --build
```

The cluster initialization container automatically configures:

* Config Server Replica Set
* Shard A Replica Set
* Shard B Replica Set
* `mongos`
* `analyticsDB`
* `analyticsDB.events`
* Hashed sharding on `userId`

The benchmark then runs through the `mongos` router.

### Stop the Environment

```bash
docker compose -f docker-compose.single.yml down
```

or:

```bash
docker compose -f docker-compose.cluster.yml down
```

To also remove the associated Docker volumes:

```bash
docker compose -f docker-compose.single.yml down -v
```

or:

```bash
docker compose -f docker-compose.cluster.yml down -v
```

> Removing volumes deletes the MongoDB data stored by that Compose environment.

---

## What This Project Demonstrates

This project provides practical experience with several distributed data engineering concepts:

### Horizontal Scaling

Instead of relying entirely on a single MongoDB server, data can be distributed across multiple shards.

### Replication

Each shard uses a three-node replica set, providing redundancy within the distributed architecture.

### Query Routing

Applications communicate with the `mongos` router, which determines where database operations should be routed within the sharded cluster.

### Automated Infrastructure Setup

The Python initialization script removes the need to manually configure each replica set and shard.

### Performance Benchmarking

The project measures several common database workloads:

* High-volume inserts
* Targeted reads
* Updates
* Aggregations

This provides a practical basis for evaluating database architecture and identifying potential scaling considerations.

---

## Limitations

This project is intentionally designed as a local learning and experimentation environment.

It does not represent a production MongoDB deployment.

Important limitations include:

* All containers run on the same physical machine.
* Docker containers share the host machine's CPU, RAM, and storage resources.
* Network latency does not represent a real multi-server deployment.
* Benchmark results are environment-dependent.
* No authentication or authorization configuration is included.
* No TLS configuration is included.
* No production monitoring or alerting is configured.
* The benchmark uses a synthetic workload.
* The recorded benchmark contains a single-node baseline; a valid independent cluster benchmark should be generated before making quantitative performance comparisons.

---

## Key Takeaways

The project demonstrates how MongoDB can be structured for distributed workloads using **replica sets and horizontal sharding**.

The main architectural takeaway is that sharding and replication address different concerns:

```text
Replication
    ↓
Redundancy + High Availability

Sharding
    ↓
Horizontal Data Distribution + Scalability

Mongos
    ↓
Query Routing

Docker Compose
    ↓
Reproducible Local Distributed Environment
```

The project also highlights an important principle in performance engineering: **benchmark results should be interpreted in the context of the test environment and workload rather than treated as universal performance guarantees.**

---

## Future Improvements

Potential extensions include:

* Run an independent and reproducible cluster benchmark.
* Compare shard distribution quantitatively.
* Add MongoDB indexes and compare query performance.
* Test different shard keys.
* Compare hashed and ranged sharding strategies.
* Introduce larger datasets.
* Add Prometheus/Grafana monitoring.
* Add authentication and TLS.
* Deploy the architecture across multiple physical or virtual machines.
* Automate benchmark result collection and comparison.

---

## Author

**Syed Muhammad Hussain**

This project was developed as a hands-on exploration of distributed databases, MongoDB sharding, Docker-based infrastructure, and data engineering performance experimentation.
