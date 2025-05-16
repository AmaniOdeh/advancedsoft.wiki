<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HopeConnect - Supporting Orphaned Children in Gaza After War</h1>
<p>Welcome to the <strong>HopeConnect</strong> project Wiki! This wiki outlines the entire backend architecture, core features, database schema, endpoints, and tools used to support orphaned children in Gaza through a secure and transparent platform for donations, sponsorships, volunteer services, and emergency aid.</p>
<hr>
<h2>📑 Table of Contents</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#1-project-overview">1. Project Overview</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#2-architecture">2. Architecture</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#3-database-design">3. Database Design</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#4-authentication--roles">4. Authentication &amp; Roles</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#5-core-features">5. Core Features</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#6-external-api-integrations">6. External API Integrations</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#7-pdf-reporting-system">7. PDF Reporting System</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#8-email-notifications">8. Email Notifications</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#9-folder-structure">9. Folder Structure</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#10-libraries--tools">10. Libraries &amp; Tools</a></p>
</li>
</ul>
<hr>
<h2>1. Project Overview</h2>
<p>HopeConnect is a RESTful API platform designed to assist orphaned children in Gaza. It provides features for:</p>
<ul>
<li>
<p>Orphan sponsorships and real-time updates.</p>
</li>
<li>
<p>Donation tracking and emergency campaigns.</p>
</li>
<li>
<p>Volunteer coordination and NGO partnerships.</p>
</li>
<li>
<p>Transparency dashboards and PDF reporting.</p>
</li>
</ul>
<hr>
<h2>2. Architecture</h2>
<p>The project uses <strong>Node.js</strong> with <strong>Express.js</strong> in a modular <strong>MVC (Model-View-Controller)</strong> architecture, supported by <strong>MySQL</strong> and <strong>Sequelize ORM</strong>.</p>
<h3>Key Layers:</h3>
<ul>
<li>
<p><strong>Routing Layer</strong>: Express routes grouped by feature.</p>
</li>
<li>
<p><strong>Controller Layer</strong>: Handles business logic, validation, and database interaction.</p>
</li>
<li>
<p><strong>Model Layer</strong>: Sequelize models map to MySQL tables.</p>
</li>
<li>
<p><strong>Middleware Layer</strong>: Includes JWT auth, error handling, and logging.</p>
</li>
</ul>
<hr>
## Database Design

The database is highly normalized and consists of **24 interconnected tables**, each serving a specific purpose in the system.

### 🗂️ Table Overview

| Table Name             | Description                                                                                      |
|------------------------|--------------------------------------------------------------------------------------------------|
| `users`                | Stores user data including name, email, password, and role (`admin`, `donor`, etc.).             |
| `orphans`              | Information about orphaned children: name, age, health, education.                              |
| `sponsors`             | Donors who provide sponsorships for orphans.                                                     |
| `sponsorships`         | Links sponsors to orphans with amount, type, and start date.                                     |
| `sponsorship_types`    | Types of sponsorships (e.g., monthly, medical, educational).                                     |
| `donations`            | Records monetary or material donations made by users.                                            |
| `donation_categories`  | Categories of donations (e.g., general fund, education, medical).                                |
| `transactions`         | Stores payment metadata from Stripe (transaction IDs, timestamps, etc.).                         |
| `emergency_campaigns`  | Data on urgent relief campaigns (title, description, target amount).                             |
| `campaign_donations`   | Associates donations with specific emergency campaigns.                                          |
| `emergency_donations`  | Emergency-specific donations tied to campaigns or direct needs.                                 |
| `orphans_activities`   | Lists activities involving orphans (e.g., workshops, visits).                                    |
| `orphan_reports`       | Updates and health/education reports for orphans, sent to sponsors as PDFs.                      |
| `reports`              | System-level or admin-generated reports (e.g., monthly summaries).                              |
| `admin_logs`           | Logs of system operations by admins for transparency and auditing.                               |
| `volunteers`           | Registered volunteers with skills and availability.                                              |
| `volunteer_types`      | Defines types of volunteer roles (e.g., doctor, driver, social worker).                          |
| `volunteer_requests`   | Requests made by orphanages for specific volunteer help.                                         |
| `volunteer_activities` | Tracks volunteer assignments to specific events or orphanage tasks.                              |
| `activity_schedule`    | Timetable entries for scheduled activities.                                                      |
| `activities`           | Activity catalog including types and descriptions (e.g., tutoring, food delivery).               |
| `rooms`                | Chat rooms created between volunteers and orphanages.                                            |
| `messages`             | Messages exchanged inside chat rooms.                                                            |
| `partners`             | NGO and charity organizations partnered with the platform.                                       |
| `admins`               | System administrators with full control access.                                                  |
| `orphanages`           | Registered orphanage institutions on the platform.                                               |
| `orphanage_reviews`    | Reviews and ratings submitted by donors for orphanage transparency.                              |

---

**Design Highlights**:
- All tables use **InnoDB** with foreign keys to maintain **referential integrity**.
- Most IDs are **auto-incremented primary keys**.
- All relational mappings follow **1-to-1, 1-to-many, and many-to-many** standards where applicable.
<h2>4. Authentication &amp; Roles</h2>
<ul>
<li>
<p><strong>JWT</strong> used for authentication.</p>
</li>
<li>
<p><strong>bcryptjs</strong> for password hashing.</p>
</li>
<li>
<p>Role-based access: <code inline="">admin</code>, <code inline="">donor</code>, <code inline="">orphanage</code>,<code inline="">orphan</code>, <code inline="">volunteer</code>,<code inline="">sponser</code>.</p>
</li>
</ul>
<hr>
<h2>5. Core Features</h2>
<h3>1. Orphan Profiles &amp; Sponsorships</h3>
<ul>
<li>
<p>Sponsors can browse orphan profiles and donate monthly or one-time.</p>
</li>
<li>
<p>Each orphan profile has education, health, and progress data.</p>
</li>
</ul>
<h3>2. Donation Management</h3>
<ul>
<li>
<p>Users donate money, goods, or services.</p>
</li>
<li>
<p>Categories include: General Fund, Education Support, Medical Aid.</p>
</li>
<li>
<p>Integrated with <strong>Stripe API</strong> for seamless transactions.</p>
</li>
<li>
<p>Track usage and history of each donation.</p>
</li>
</ul>
<h3>3. Volunteer Matching System</h3>
<ul>
<li>
<p>Volunteers register their skills and availability.</p>
</li>
<li>
<p>Orphanages request help.</p>
</li>
<li>
<p>Matching is based on type, location, and schedule.</p>
</li>
</ul>
<h3>4. Emergency Support</h3>
<ul>
<li>
<p>Urgent relief campaigns for food, medical needs, and shelters.</p>
</li>
<li>
<p>Linked to donation system.</p>
</li>
<li>
<p>Sent as alerts via email.</p>
</li>
</ul>
<h3>5. Transparency &amp; Reporting</h3>
<ul>
<li>
<p>Orphan reports generated as PDFs and sent to sponsors.</p>
</li>
<li>
<p>Admin logs and data audit trails.</p>
</li>
<li>
<p>Donor dashboards.</p>
</li>
</ul>
<h3>6. Logistics &amp; Distribution</h3>
<ul>
<li>
<p>Track delivery of goods.</p>
</li>
<li>
<p>Assign orphanage and volunteer delivery.</p>
</li>
</ul>
<hr>
<h2>6. External API Integrations</h2>
<ul>
<li>
<p><strong>Stripe</strong>: Payment gateway for donations.</p>
</li>
<li>
<p><strong>Nodemailer</strong>: Email notifications (for donations, reports, emergency alerts).</p>
</li>
<li>
<p>(Optional) <strong>Google Maps API</strong>: For logistical mapping.</p>
</li>
</ul>
<hr>
<h2>7. PDF Reporting System</h2>
<ul>
<li>
<p>Automatically generates PDF updates about orphan conditions, donation summaries, and impact reports.</p>
</li>
<li>
<p>Built using <code inline="">pdfkit</code>, stored securely in the server, downloadable via protected endpoints.</p>
</li>
</ul>
<hr>
<h2>8. Email Notifications</h2>
<ul>
<li>
<p>Sent on:</p>
<ul>
<li>
<p>New donation received</p>
</li>
<li>
<p>Sponsorship confirmation</p>
</li>
<li>
<p>Emergency campaigns</p>
</li>
<li>
<p>Report delivery</p>
</li>
</ul>
</li>
<li>
<p>Built with <code inline="">Nodemailer</code>, uses dynamic templates.</p>
</li>
</ul>
<hr>
<h2>9. Folder Structure</h2>
<pre><code>HopeConnect/
├── controllers/
├── routes/
├── models/
├── middlewares/
├── utils/               # PDF, email, stripe
├── config/              # DB and auth configs
├── public/reports/     # Generated PDFs
├── .env
├── app.js
└── README.md
</code></pre>
<hr>
<h2>10. Libraries &amp; Tools</h2>
<h3>🧰 Libraries</h3>
<ul>
<li>
<p><code inline="">express</code></p>
</li>
<li>
<p><code inline="">sequelize</code></p>
</li>
<li>
<p><code inline="">bcryptjs</code></p>
</li>
<li>
<p><code inline="">jsonwebtoken</code></p>
</li>
<li>
<p><code inline="">dotenv</code></p>
</li>
<li>
<p><code inline="">pdfkit</code></p>
</li>
<li>
<p><code inline="">nodemailer</code></p>
</li>
<li>
<p><code inline="">stripe</code></p>
</li>
</ul>
<h3>🔧 Tools</h3>
<ul>
<li>
<p><strong>Postman</strong> – API testing &amp; documentation</p>
</li>
<li>
<p><strong>GitHub</strong> – Version control &amp; collaboration</p>
</li>
<li>
<p><strong>MySQL Workbench</strong> – Database management</p>
</li>
<li>
<p><strong>VS Code</strong> – Development IDE</p>
</li>
</ul>
<hr>
<blockquote>
<p>© 2025 HopeConnect Project – All Rights Reserved</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># HopeConnect - Supporting Orphaned Children in Gaza After War

Welcome to the **HopeConnect** project Wiki! This wiki outlines the entire backend architecture, core features, database schema, endpoints, and tools used to support orphaned children in Gaza through a secure and transparent platform for donations, sponsorships, volunteer services, and emergency aid.

---

## 📑 Table of Contents

* [[1. Project Overview](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#1-project-overview)](#1-project-overview)
* [[2. Architecture](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#2-architecture)](#2-architecture)
* [[3. Database Design](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#3-database-design)](#3-database-design)
* [[4. Authentication & Roles](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#4-authentication--roles)](#4-authentication--roles)
* [[5. Core Features](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#5-core-features)](#5-core-features)
* [[6. External API Integrations](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#6-external-api-integrations)](#6-external-api-integrations)
* [[7. PDF Reporting System](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#7-pdf-reporting-system)](#7-pdf-reporting-system)
* [[8. Email Notifications](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#8-email-notifications)](#8-email-notifications)
* [[9. Folder Structure](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#9-folder-structure)](#9-folder-structure)
* [[10. Libraries & Tools](https://chatgpt.com/c/6827780c-5f9c-8006-b5ca-6f0f590a4971#10-libraries--tools)](#10-libraries--tools)

---

## 1. Project Overview

HopeConnect is a RESTful API platform designed to assist orphaned children in Gaza. It provides features for:

* Orphan sponsorships and real-time updates.
* Donation tracking and emergency campaigns.
* Volunteer coordination and NGO partnerships.
* Transparency dashboards and PDF reporting.

---

## 2. Architecture

The project uses **Node.js** with **Express.js** in a modular **MVC (Model-View-Controller)** architecture, supported by **MySQL** and **Sequelize ORM**.

### Key Layers:

* **Routing Layer**: Express routes grouped by feature.
* **Controller Layer**: Handles business logic, validation, and database interaction.
* **Model Layer**: Sequelize models map to MySQL tables.
* **Middleware Layer**: Includes JWT auth, error handling, and logging.

---

## 3. Database Design

The database is highly normalized and consists of 24 interconnected tables. Below is a summary of the main tables and their purposes:

### 📋 Core Tables

| Table          | Description                                                                                               |
| -------------- | --------------------------------------------------------------------------------------------------------- |
| `users`        | Stores user data including name, email, password, and role (admin, donor, volunteer, partner, orphanage). |
| `orphans`      | Information on orphaned children (name, age, education, health status).                                   |
| `sponsorships` | Links orphans to sponsors with amount, type, and start date.                                              |
| `sponsors`     | Details about the donors sponsoring orphans.                                                              |

### 💰 Donations & Transactions

| Table                 | Description                                           |
| --------------------- | ----------------------------------------------------- |
| `donations`           | Records financial or material donations.              |
| `donation_categories` | Categories like general fund, education, and medical. |
| `transactions`        | Includes Stripe references and payment metadata.      |

### 🤝 Volunteers & Matching

| Table                  | Description                                                    |
| ---------------------- | -------------------------------------------------------------- |
| `volunteers`           | Volunteer registration info including skills and availability. |
| `volunteer_requests`   | Requests from orphanages for specific types of help.           |
| `volunteer_activities` | Tracks volunteer assignments to events or activities.          |

### 🚨 Emergency & Campaigns

| Table                 | Description                            |
| --------------------- | -------------------------------------- |
| `emergency_campaigns` | Data on urgent relief campaigns.       |
| `campaign_donations`  | Links donations directly to campaigns. |

### 📑 Reports & Transparency

| Table            | Description                                         |
| ---------------- | --------------------------------------------------- |
| `orphan_reports` | Generated PDFs on orphan updates or health reports. |
| `reports`        | General system or admin reports.                    |
| `admin_logs`     | Activity logs for transparency.                     |

### 📦 Logistics

| Table          | Description                                     |
| -------------- | ----------------------------------------------- |
| `resources`    | Physical goods like food, clothes, or medicine. |
| `distribution` | Tracks deliveries to orphanages.                |

### 🌍 Partners & Communication

| Table      | Description                                 |
| ---------- | ------------------------------------------- |
| `partners` | NGOs and verified orphanage partners.       |
| `rooms`    | Chatroom support (volunteer <-> orphanage). |
| `messages` | Text communication between users.           |

All tables are relational, normalized, and use foreign keys to ensure data integrity.

---

## 4. Authentication & Roles

* **JWT** used for authentication.
* **bcryptjs** for password hashing.
* Role-based access: `admin`, `donor`, `orphanage`, `volunteer`, `partner`.

---

## 5. Core Features

### 1. Orphan Profiles & Sponsorships

* Sponsors can browse orphan profiles and donate monthly or one-time.
* Each orphan profile has education, health, and progress data.

### 2. Donation Management

* Users donate money, goods, or services.
* Categories include: General Fund, Education Support, Medical Aid.
* Integrated with **Stripe API** for seamless transactions.
* Track usage and history of each donation.

### 3. Volunteer Matching System

* Volunteers register their skills and availability.
* Orphanages request help.
* Matching is based on type, location, and schedule.

### 4. Emergency Support

* Urgent relief campaigns for food, medical needs, and shelters.
* Linked to donation system.
* Sent as alerts via email.

### 5. Transparency & Reporting

* Orphan reports generated as PDFs and sent to sponsors.
* Admin logs and data audit trails.
* Donor dashboards.

### 6. Logistics & Distribution

* Track delivery of goods.
* Assign orphanage and volunteer delivery.

---

## 6. External API Integrations

* **Stripe**: Payment gateway for donations.
* **Nodemailer**: Email notifications (for donations, reports, emergency alerts).
* (Optional) **Google Maps API**: For logistical mapping.

---

## 7. PDF Reporting System

* Automatically generates PDF updates about orphan conditions, donation summaries, and impact reports.
* Built using `pdfkit`, stored securely in the server, downloadable via protected endpoints.

---

## 8. Email Notifications

* Sent on:

  * New donation received
  * Sponsorship confirmation
  * Emergency campaigns
  * Report delivery
* Built with `Nodemailer`, uses dynamic templates.

---

## 9. Folder Structure

```
HopeConnect/
├── controllers/
├── routes/
├── models/
├── middlewares/
├── utils/               # PDF, email, stripe
├── config/              # DB and auth configs
├── public/reports/     # Generated PDFs
├── .env
├── app.js
└── README.md
```

---

## 10. Libraries & Tools

### 🧰 Libraries

* `express`
* `sequelize`
* `bcryptjs`
* `jsonwebtoken`
* `dotenv`
* `pdfkit`
* `nodemailer`
* `stripe`

### 🔧 Tools

* **Postman** – API testing & documentation
* **GitHub** – Version control & collaboration
* **MySQL Workbench** – Database management
* **VS Code** – Development IDE

---

> © 2025 HopeConnect Project – All Rights Reserved