# LeaseApp — Homeowner & Tenant Lease Digitization Platform

**LeaseApp** is a multi-tenant rental lease agreement digitization web application built for a Nova Scotia real estate workflow. It streamlines property leasing by allowing homeowners to initiate lease agreements, dispatch secure invitation links to prospective tenants, collect digital signatures, and automatically generate finalized PDF lease documents.

---

## Key Features

- **Homeowner & Tenant Workflows:** Dedicated portals for homeowners/landlords to create and manage property lease agreements and for prospective tenants to review and complete them.
- **Secure Shareable Lease Links:** Homeowners can generate and send unique invitation links directly to tenants for remote onboarding.
- **Automated Email Notifications:** Integrated Jakarta Mail (SMTP) notifications alert tenants when a lease is ready for review and notify both parties once signed.
- **Digital Signature Capture:** Prospective tenants can fill in required details and sign lease agreements directly within the browser.
- **Automated PDF Generation:** Compiles completed lease data and digital signatures into standardized, downloadable PDF lease agreements.
- **Multi-Tenant Architecture:** Supports multiple homeowners, properties, and concurrent lease workflows cleanly separated in the database.

---

## Tech Stack

- **Backend:** Java, Jakarta EE (JSP / Servlets), JDBC
- **Frontend:** HTML5, CSS3, JavaScript
- **Database:** MySQL
- **Email Service:** Jakarta Mail (SMTP)
- **PDF Engine:** Java PDF Generation Library
- **Server / Runtime:** Apache Tomcat (9/10+)

---

## Project Structure

    Nova_ws/
    └── LeaseApp/
        ├── src/                # Java Servlets, models, DAO classes, and PDF/email utilities
        ├── WebContent/         # JSP pages, HTML/CSS/JS assets, and WEB-INF configuration
        └── sql/                # Database schema and table setup scripts

---

## Getting Started

### Prerequisites

- **JDK 17+** (or JDK 11+)
- **Apache Tomcat 10+** (compatible with `jakarta.servlet` and `jakarta.mail`)
- **MySQL 8.0+**
- An SMTP email account (e.g., Gmail App Password) for sending tenant lease links

### Installation & Setup

1. **Clone the repository:**

       git clone https://github.com/kishoreS-cell/Nova_ws.git
       cd Nova_ws/LeaseApp

2. **Configure the MySQL database:**
   - Create a database (e.g., `leaseapp_db`) in MySQL.
   - Run the SQL schema scripts located inside the project to create the homeowner, tenant, property, and lease tables.

3. **Update database & SMTP credentials:**
   - Configure your MySQL connection URL, username, and password in the database configuration class/properties file.
   - Add your SMTP host, port, sender email, and app password for Jakarta Mail notifications.

4. **Deploy to Apache Tomcat:**
   - Import `LeaseApp` as a Dynamic Web Project in **Eclipse** (or build a `.war` file).
   - Add the required JAR dependencies (`mysql-connector-j`, `jakarta.mail`, PDF library) to `WEB-INF/lib`.
   - Start the Tomcat server and open:

         http://localhost:8080/LeaseApp

---

## Usage

1. **Homeowner Setup:** Register or log in as a homeowner and create a new residential lease agreement with property and rental terms.
2. **Invite Tenant:** Enter the prospective tenant's email address to generate and send a secure lease completion link.
3. **Tenant Review & Signing:** The tenant opens the link, verifies the lease details, completes their information, and submits their digital signature.
4. **Download Final Lease:** Both the homeowner and tenant receive confirmation and can download the finalized, signed PDF lease agreement.

---

## Author

- **Kishore S** – [@kishoreS-cell](https://github.com/kishoreS-cell)
