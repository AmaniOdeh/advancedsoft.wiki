<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HopeConnect - Supporting Orphaned Children in Gaza After War</h1>
<p>Welcome to the <strong>HopeConnect</strong> project Wiki. This document outlines the backend architecture, core features, database schema, endpoints, and tools used to support orphaned children in Gaza through a secure and transparent platform for donations, sponsorships, volunteer services, and emergency aid.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
  <li><a href="#project-overview">Project Overview</a></li>
  <li><a href="#architecture">Architecture</a></li>
  <li><a href="#database-design">Database Design</a></li>
  <li><a href="#authentication-roles">Authentication & Roles</a></li>
  <li><a href="#core-features">Core Features</a></li>
  <li><a href="#external-api-integrations">External API Integrations</a></li>
  <li><a href="#pdf-reporting-system">PDF Reporting System</a></li>
  <li><a href="#email-notifications">Email Notifications</a></li>
  <li><a href="#folder-structure">Folder Structure</a></li>
  <li><a href="#libraries-tools">Libraries & Tools</a></li>
</ol>
<hr>
<h2 id="project-overview">1. Project Overview</h2>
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
<h2 id="architecture">2. Architecture</h2>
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
<h2 id="database-design">3. Database Design</h2>
<p>The database is highly normalized and consists of 24 interconnected tables, each serving a specific purpose.</p>
<h3>Table Overview</h3>

Table Name | Description
-- | --
users | Stores user data including name, email, password, and role.
orphans | Information about orphaned children: name, age, health, education.
sponsors | Donors who provide sponsorships for orphans.
sponsorships | Links sponsors to orphans with amount, type, and start date.
sponsorship_types | Types of sponsorships (e.g., monthly, medical, educational).
donations | Records monetary or material donations made by users.
donation_categories | Categories of donations (e.g., general fund, education, medical).
transactions | Stores payment metadata from Stripe.
emergency_campaigns | Data on urgent relief campaigns.
campaign_donations | Associates donations with emergency campaigns.
emergency_donations | Emergency-specific donations tied to campaigns.
orphans_activities | Activities involving orphans.
orphan_reports | Reports for orphans, sent to sponsors as PDFs.
reports | Admin or system-generated reports.
admin_logs | Logs of actions performed by admins.
volunteers | Registered volunteers with skills and availability.
volunteer_types | Defines types of volunteer roles.
volunteer_requests | Requests made by orphanages for specific volunteers.
volunteer_activities | Tracks volunteer assignments to events or orphanage tasks.
activity_schedule | Timetable entries for scheduled activities.
activities | Catalog of activities including descriptions.
rooms | Chat rooms for volunteers and orphanages.
messages | Messages exchanged in rooms.
partners | NGOs and charities partnered with the platform.
admins | Admin accounts with full access.
orphanages | Registered orphanage institutions.
orphanage_reviews | Reviews submitted by donors about orphanages.
delivery_requests | To connect financial donations to volunteers and track the status and location of each delivery.

<h3>Design Highlights:</h3>
<ul>
<li>
<p>All tables use InnoDB with foreign keys.</p>
</li>
<li>
<p>IDs are auto-incremented primary keys.</p>
</li>
<li>
<p>Supports 1-to-1, 1-to-many, and many-to-many relationships.</p>
</li>
</ul>
<hr>
<h2 id="authentication-roles">4. Authentication &amp; Roles</h2>
<ul>
<li>
<p><strong>JWT</strong> is used for secure authentication.</p>
</li>
<li>
<p><strong>bcryptjs</strong> is used to hash passwords.</p>
</li>
<li>
<p><strong>Verification</strong> An optional verification system is used to confirm the authenticity of orphanage accounts before they can post reports or receive donations.
.</p>
</li>
<li>
<p>Role-based access system includes: <code inline="">admin</code>, <code inline="">donor</code>, <code inline="">orphanage</code>, <code inline="">volunteer</code>, <code inline="">partner</code>.</p>
</li>
</ul>
<hr>
<h2 id="core-features">5. Core Features</h2>
<h3>Orphan Profiles &amp; Sponsorships</h3>
<p>Donors can browse orphan profiles and sponsor a child monthly or one-time. Each profile includes health, education, and personal data. Sponsorships are tracked and linked directly to each child and donor.</p>
<h3>Donation Management</h3>
<p>Users can donate to:</p>
<ul>
<li>
<p>Individual orphans</p>
</li>
<li>
<p>Specific rooms (e.g., education, living space)</p>
</li>
<li>
<p>Entire orphanages</p>
</li>
</ul>
<p>Donations are categorized (education, food, medical) and processed via Stripe. All transaction data is recorded and verified.</p>
<h3>Volunteer Matching System</h3>
<p>Volunteers register their skills and availability. They can:</p>
<ul>
<li>
<p>View requests from orphanages matching their type</p>
</li>
<li>
<p>Submit participation requests</p>
</li>
<li>
<p>Receive approval or rejection from orphanages</p>
</li>
<li>
<p>Participate in scheduled activities</p>
</li>
</ul>
<h3>Emergency Support System</h3>
<p>Admins and orphanages can create campaigns for urgent cases. Donors are notified by email and can contribute quickly. Emergency donations are stored and tracked independently.</p>
<h3>Orphanage Reviews & Ratings</h3>
<p>Donors can leave reviews and ratings for orphanages they interact with.

Each review includes:
- A star rating (1–5)
- A comment or feedback

These reviews help maintain transparency and accountability within the system. They are stored in the `orphanage_reviews` table and linked to the donor and the orphanage.
</p>

<h3>Transparency &amp; Reporting</h3>
<p>Orphanages submit periodic reports about children. Reports are:</p>
<ul>
<li>
<p>Converted to PDFs using pdfkit</p>
</li>
<li>
<p>Stored securely</p>
</li>
<li>
<p>Emailed to sponsors automatically</p>
</li>
</ul>
<h3>Logistics &amp; Resource Distribution</h3>
<p>Manages distribution of physical goods (food, clothing, medicine). Each delivery is:</p>
<ul>
<li>
<p>Tracked with recipient and date</p>
</li>
<li>
<p>Assigned to a volunteer</p>
</li>
<li>
<p>Logged in the system</p>
</li>
<h3>Revenue Model & Sustainability </h3>
<li>Transaction Fee System </li>
<li>Transaction History Dashboard </li>
<li>Partner Management System </li>

<p>The system includes a transaction fee mechanism that deducts a small percentage from each donation to support operational costs, and records the full, fee, and net amounts. It also features a partner management system to organize collaborations with NGOs and charities, along with an admin dashboard for tracking donation totals and collected fees.</p>

</ul>
<hr>
<h2 id="external-api-integrations">6. External API Integrations</h2>
<ul>
<li>
<p><strong>Stripe</strong> for secure payment processing</p>
</li>
<li>
<p><strong>Nodemailer</strong> for sending email alerts and reports</p>
</li>
<li>
<p><strong>Google Maps API</strong> (optional) for delivery routing</p>
</li>
</ul>
<hr>
<h2 id="pdf-reporting-system">7. PDF Reporting System</h2>
<ul>
<li>
<p>Reports generated with <code inline="">pdfkit</code></p>
</li>
<li>
<p>Stored in a protected folder</p>
</li>
<li>
<p>Delivered via email to sponsors</p>
</li>
</ul>
<hr>
<h2 id="email-notifications">8. Email Notifications</h2>
<p>Notifications are sent for:</p>
<ul>
<li>
<p>New donations</p>
</li>
<li>
<p>Sponsorship confirmations</p>
</li>
<li>
<p>Emergency campaign launches</p>
</li>
<li>
<p>Report deliveries</p>
</li>
</ul>
<hr>
<h2 id="folder-structure">9. Folder Structure</h2>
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
<h2 id="libraries-tools">10. Libraries &amp; Tools</h2>
<h3>Libraries</h3>
<ul>
<li>
<p>express</p>
</li>
<li>
<p>sequelize</p>
</li>
<li>
<p>bcryptjs</p>
</li>
<li>
<p>jsonwebtoken</p>
</li>
<li>
<p>dotenv</p>
</li>
<li>
<p>pdfkit</p>
</li>
<li>
<p>nodemailer</p>
</li>
<li>
<p>stripe</p>
</li>
</ul>
<h3>Tools</h3>
<ul>
<li>
<p>Postman – API testing &amp; documentation</p>
</li>
<li>
<p>GitHub – Version control</p>
</li>
<li>
<p>MySQL Workbench – Database management</p>
</li>
<li>
<p>VS Code – Development IDE</p>
</li>
</ul>
<hr>
<p>© 2025 HopeConnect Project – All Rights Reserved</p></body></html><!--EndFragment-->
