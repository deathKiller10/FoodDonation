#  Food Connect: A Food Donation Application

A full-stack Java web application designed to bridge the gap between food surplus (from donors like restaurants) and food scarcity (at institutions like children's care and old-age homes). This project is a two-sided marketplace that allows donors to post available food and homes to claim it in real-time.

---

## Core Modules & Features

This application is built around two main user journeys that fulfill the 5 core hackathon modules.

### 1. The Donor (Provider)
* **Secure Registration & Login:** Donors (restaurants, businesses) can create an account and log in.
* **Module 2: Post New Donation:** A logged-in donor can post a new food donation by filling out a simple form. This runs an `INSERT` query and lists the item with an 'AVAILABLE' status.
* **Module 1: Donor Dashboard:** The donor has a personal dashboard that runs a `SELECT` query to show a complete history of *only their* donations (both available and claimed).
* **Module 5: Donation Management:** Donors have full control over their posts.
    * **Edit:** They can **Edit** the details (quantity, pickup time) of any 'AVAILABLE' donation.
    * **Delete:** They can **Delete** any 'AVAILABLE' donation from the marketplace.

### 2. The Home (Receiver)
* **Secure Registration & Login:** Homes (Children Care, Old Age Homes) can create an account and log in.
* **Module 3: Home Marketplace:** The home's main dashboard is a live marketplace that runs a `SELECT ... WHERE status = 'AVAILABLE'` query to show *all* available food from *all* donors.
* **Module 4: Claim Donation:** This is the core transaction.
    * A home can click "Claim" on any available item.
    * This triggers an atomic `UPDATE` query (`UPDATE ... SET status = 'CLAIMED' ... WHERE status = 'AVAILABLE'`).
    * This "First-Come, First-Served" logic prevents race conditions (two homes claiming the same item) and instantly removes the item from the marketplace for all other users.

---

## Technical Stack & Architecture

This project is built using a classic 3-tier architecture (Model-View-Controller) with several production-ready features.

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Backend** | **Spring Boot** | Core application framework (using Spring MVC). |
| **Frontend** | **Thymeleaf** | Server-side rendered HTML templates. |
| **Styling** | **Tailwind CSS** | Utility-first CSS framework for a clean, modern UI. |
| **Database** | **PostgreSQL** | A robust, open-source relational database. |
| **Data Access** | **Plain JDBC** | Full control over all SQL queries and database interactions. |

### Advanced Features

Beyond the basics, this project implements two advanced features for performance and monitoring:

1.  **Hikari Connection Pooling:** The application was refactored from a simple `DriverManager` (one connection per query) to use a **Spring-managed Hikari `DataSource`**. This high-performance connection pool re-uses a set of "idle" database connections, drastically reducing latency and improving application throughput.
2.  **Log4j 2 Logging:** All `System.out` calls were replaced with a **Log4j 2** implementation. The `log4j2.xml` configuration file is set up to:
    * Log all `INFO` level events to the console.
    * Log all `DEBUG` level events (including detailed request traces and errors) to a persistent `logs/app.log` file, making debugging and monitoring easy.

---

