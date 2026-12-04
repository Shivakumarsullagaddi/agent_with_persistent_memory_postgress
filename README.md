# AIM: Understanding ADK Agents With and Without Persistent Memory

This project is based on the Google Codelab: [Building Persistent AI Agents with ADK and CloudSQL](https://codelabs.developers.google.com/persistent-adk-cloudsql).  
Instead of Cloud SQL, I implemented it locally using **PostgreSQL** (and it can also be paired with **local models**).

📘 **[End-to-End Local Setup Guide](docs/SETUP.md)**: install, run locally, and switch to PostgreSQL-backed persistent memory.

### When to Use Persistent Memory (Based on Business Use Case)
- **Development:** Use `InMemorySessionService` (ephemeral session memory).
- **Production:** Use `DatabaseSessionService` (PostgreSQL, MySQL, or SQLite).

# Without Persistent Memory (ephemeral)
### InMemory , memory is wiped out if server restarts

## Session A 

<img width="1296" height="752" alt="image" src="https://github.com/user-attachments/assets/2092899b-46df-41d2-aa69-597ac973e773" />

## Session B

<img width="1292" height="343" alt="image" src="https://github.com/user-attachments/assets/690c5cd7-e435-4920-ad9d-eb662f4cf795" />

# Persistent Memory - DatabaseSessionService (PostgreSQL) : everything stays on the disk even after server restarts
### we can control memory shared across the session (e.g., by user_id using the user: prefix) or session based

## Session A 

<img width="1233" height="717" alt="image" src="https://github.com/user-attachments/assets/a972bedc-1038-4575-abf8-2c225a718c02" />

## Session B

<img width="913" height="553" alt="image" src="https://github.com/user-attachments/assets/938ceb04-b455-4d2a-891f-a05fcf6ab255" />


## PostgreSQL 
### sessions
<img width="1170" height="246" alt="image" src="https://github.com/user-attachments/assets/6ce7365c-5beb-4ce5-8a0a-1c79c0184d5d" />

### events
<img width="1213" height="397" alt="image" src="https://github.com/user-attachments/assets/8a61d85b-2e90-464f-8be3-fcea3a4eb11a" />

### user states
<img width="933" height="265" alt="image" src="https://github.com/user-attachments/assets/b5aa961c-857b-4c9d-a477-38b3a4238c8f" />

# Cafe Concierge: ADK Agent with PostgreSQL Persistent Memory

📘 **[End-to-End Local Setup Guide](docs/SETUP.md)**: install, run locally, and switch to PostgreSQL-backed persistent memory.
