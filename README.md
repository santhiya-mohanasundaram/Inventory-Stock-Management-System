# Inventory & Stock Management System

A robust, enterprise-grade Inventory & Stock Management System backend service designed to track product catalogs, warehouse stock levels, suppliers, purchase orders, and stock movements (inward receipts and outward dispatches).

## Repository Overview

This repository hosts the core backend services, database schemas, and RESTful APIs for the Inventory & Stock Management System.

### Core Modules & Capabilities
- **Product & Category Management**: Catalog SKU tracking, categorization, safety stock levels, and deficit monitoring.
- **Supplier & Procurement Management**: Verified vendor directory, contact details, and purchase order lifecycles.
- **Stock Movement Operations**:
  - **Stock Inward**: Tracking incoming vendor shipments and automated warehouse stock replenishment.
  - **Stock Outward**: Requisition logging, dispatch tracking, and stock-level availability safeguards.
- **Automated Alerts**: Real-time low-stock and out-of-stock safety notifications.
- **Analytics & Reporting**: Purchase expenditure breakdowns, supplier order analytics, and exportable reports.

## Getting Started

### Prerequisites
- Java 17+ / Node.js 18+ (depending on runtime implementation)
- Relational Database (MySQL / PostgreSQL)
- Git

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/santhiya-mohanasundaram/Inventory-Stock-Management-System.git
   cd Inventory-Stock-Management-System
   ```

2. **Environment Configuration:**
   Copy the example environment configuration and update database credentials:
   ```bash
   cp .env.example .env
   ```

3. **Database Setup:**
   Configure your database connection parameters in your environment configuration or application properties.

---

*Note: All frontend client interfaces are maintained in separate client repositories.*
