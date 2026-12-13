# StockSense — Smart Inventory Management System

A full-stack inventory management platform designed to help businesses track stock, manage transactions, monitor inventory performance, and streamline day-to-day operations.

[Live Demo](https://stock-sense-beta-amber.vercel.app/)

## Overview

StockSense is a web-based inventory management system that provides a centralized platform for managing products, suppliers, stock movements, and business operations.
It includes role-based access control, an analytics dashboard, transaction tracking, and report generation to help users maintain better visibility and control over their inventory.

## Features

- **Inventory Management:** Add, update, and manage inventory items and stock levels.
- **Analytics Dashboard:** Monitor inventory performance through visual dashboards and charts.
- **Role-Based Access Control:** Separate permissions for Admin, Manager, and Staff roles.
- **Transaction History:** Track inventory movements and maintain transaction records.
- **Report Generation:** Export inventory reports in PDF and Excel formats.
- **Supplier Management:** Organize and manage supplier information.
- **Notifications:** Stay informed about relevant inventory updates.
- **User Management:** Manage users and their access to the platform.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Styling | See project dependencies |
| Backend | Next.js API Routes |
| Database | Prisma ORM with configured database |
| Authentication | NextAuth.js, bcrypt |
| Data Visualization | See project dependencies |
| Testing | Python, Pytest, Selenium |
| Deployment | Vercel |

## Screenshots

Add actual application screenshots here.

Recommended screenshots:
- Dashboard
- Inventory management
- Transaction history
- Reports
- User management

## Getting Started

### Prerequisites

Make sure you have the following installed:
- Node.js
- npm
- Git
- A database compatible with the project's Prisma configuration

### 1. Clone the repository

```bash
git clone https://github.com/shrithik185/StockSense.git
cd StockSense
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the root directory and configure the variables required by the application.
Refer to the project's Prisma configuration, authentication setup, and existing environment-variable references for the exact required names.
Never commit real credentials, database passwords, or authentication secrets.

### 4. Configure the database

Run the Prisma commands appropriate to the project's database setup and migrations.

```bash
npx prisma generate
npx prisma migrate dev
```

### 5. Start the development server

```bash
npm run dev
```

Open http://localhost:3000 in your browser.

## Demo Credentials

The repository's development seed script includes the following demo accounts:

| Role | Email | Password |
|---|---|---|
| Admin | [admin@stocksense.com](mailto:admin@stocksense.com) | `Admin@123` |
| Manager | [manager@stocksense.com](mailto:manager@stocksense.com) | `Manager@123` |
| Staff | [staff@stocksense.com](mailto:staff@stocksense.com) | `Staff@123` |

> These are development/demo credentials. Do not use them in a production deployment.

## Testing

The repository includes Python-based end-to-end tests using Pytest and Selenium.
Install the Python test dependencies using the project's test requirements, then configure the browser and application environment before running the suite.

```bash
pytest
```

## Project Structure

```text
StockSense/
├── app/            # Application pages and API routes
├── components/     # Reusable UI components
├── lib/            # Shared utilities and authentication
├── prisma/         # Database schema and seed data
├── tests/          # Automated tests
├── public/         # Static assets
├── package.json
└── README.md
```

## Security Notes

- Authentication uses credential verification with bcrypt.
- User access is organized by role.
- Keep environment variables and database credentials private.
- The development database reset endpoint is not available in production and should only be used with disposable local development data.

## Future Improvements

Potential areas for further development:
- Advanced inventory forecasting.
- More detailed analytics and reporting.
- Automated low-stock alerts.
- Enhanced supplier and purchase-order workflows.

## Author

**Hrithik Sharma**
GitHub: [@shrithik185](https://github.com/shrithik185)

If you find this project useful, consider giving the repository a ⭐ on GitHub.
