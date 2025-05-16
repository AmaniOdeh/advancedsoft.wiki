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
<## 5. Core Features (Detailed Breakdown)

### 🧒 1. Orphan Profiles & Sponsorships

**Feature Description:**  
The system allows donors to browse detailed profiles of orphaned children and sponsor them either on a monthly basis or as a one-time donation.

**What We Implemented:**
- Each orphan has a complete profile including name, age, health status, educational level, and living conditions.
- A sponsorship can be created and linked to a specific orphan, including the sponsorship type (educational, medical, etc.), amount, and start date.
- The relationship between donors and orphans is managed through the `sponsorships` table.
- This system helps ensure that every orphan receives consistent support and that donors can follow the child’s development.

---

### 💸 2. Donation Management

**Feature Description:**  
Users can donate financial or material support to orphans, orphanages, or specific needs. The donation system is designed to be flexible, transparent, and secure.

**Donation Types Supported:**
- **Orphan Donations**: Directed to a specific child outside of the sponsorship system.
- **Room Donations**: Support to improve the living or study environment of orphans (e.g., furniture, supplies).
- **Orphanage Donations**: General donations to support the operations and needs of an entire orphanage.

**What We Implemented:**
- Donations can be categorized (e.g., education, food, medical, psychological support).
- All payments are securely handled via **Stripe integration**. Upon donation:
  - A Stripe payment session is created.
  - Payment metadata is stored in the `transactions` table.
  - Donation entries are linked to users and their selected target (orphan/room/orphanage).
- Confirmation emails are sent after successful donations.
- The system validates all transactions before logging them, ensuring reliability and integrity.

---

### 🤝 3. Volunteer Matching System

**Feature Description:**  
Volunteers can join the platform and offer their services to orphanages based on their skillset and availability. The system helps match volunteers to the right tasks.

**What We Implemented:**
- Volunteers register and specify their **type of volunteering**, such as:
  - Education (tutors, trainers)
  - Healthcare (doctors, nurses)
  - Mental health support (counselors, therapists)
  - Logistics and delivery
  - Events and entertainment
- Orphanages post **volunteering requests** based on current needs.
- Volunteers can **view relevant announcements** filtered by their type and availability.
- Volunteers **submit participation requests** to specific orphanage activities.
- Orphanages review and **approve or reject** each request.
- Approved volunteers are assigned and scheduled, and their status is tracked (Pending, Approved, Completed).

This feature enhances organization-wide collaboration, boosts engagement, and ensures each activity is supported by the right people.

---

### 🚨 4. Emergency Support System

**Feature Description:**  
In crisis situations such as war or natural disasters, orphanages can launch emergency relief campaigns to quickly gather funds and resources.

**What We Implemented:**
- Orphanages or admins can create emergency campaigns with:
  - Title
  - Description
  - Financial goal
  - Target category (food, shelter, medicine)
- The campaign is listed publicly for users to support.
- Emergency donations are stored separately and linked to the campaign.
- All donors are **automatically notified via email** when a new emergency campaign is launched.
- These campaigns encourage fast and focused community response in urgent situations.

---

### 📑 5. Transparency & Reporting

**Feature Description:**  
To maintain trust and transparency, the platform generates reports about orphans and donation impact. These are shared with sponsors and donors regularly.

**What We Implemented:**
- Orphanages can submit detailed reports about a child’s progress, health updates, or special needs.
- Reports are converted to **PDF documents using `pdfkit`**, securely stored on the server.
- The system sends the report **automatically via email** to the corresponding sponsor once it's submitted.
- Admins can view and audit historical reports, ensuring full traceability.

This system enhances visibility and gives donors a sense of involvement and impact.

---

### 📦 6. Logistics & Resource Distribution

**Feature Description:**  
The platform manages the movement and delivery of physical goods (food, clothes, medicine) donated to orphanages.

**What We Implemented:**
- A `resources` table tracks incoming goods and stock levels.
- A `distribution` table logs delivery of resources, including:
  - Recipient (orphan, room, orphanage)
  - Responsible volunteer or staff
  - Date and quantity
- Volunteers assigned to distribution activities are linked to specific deliveries.
- This ensures every donation reaches its intended destination and is logged accurately.

**Optional Integration:**
- Mapping systems like **Google Maps API** can be integrated to visualize delivery routes and optimize logistics.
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
