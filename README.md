# Rekord: Fleet & Logistics Manager 🚛

Rekord is a scalable mobile ERP solution architected for transport businesses to manage complex logistics operations. It streamlines fleet management by tracking over ₹1M+ in monthly expenses through a robust, offline-resilient architecture.

## 🚀 Key Features

- **Dual-Mode Security (RBAC):** Custom "Owner" and "Operator" session management. Owners maintain full administrative control, while Operators use PIN-based access for restricted project-specific tasks.
- **Financial Ledger Suite:** Specialized modules for tracking vehicle trips, diesel credits (Petrol Pump ledgers), and driver advances.
- **Automated Reporting:** Integration with **SheetJS** to generate on-demand Excel statements for Trucks, Pumps, and Projects.
- **Session Management:** Built with an offline-resilient flow to ensure data integrity in areas with poor connectivity.

## 🛠 Tech Stack

- **Frontend:** React Native, Expo, TypeScript
- **Backend/Database:** Supabase (PostgreSQL)
- **Business Logic:** PostgreSQL RPC Functions (SQL)
- **Data Export:** SheetJS

## 🏗 System Architecture

The application utilizes a **Hub-and-Spoke** database model where the Owner acts as the central hub. Operators are granted temporary, high-security "sessions" to input data without gaining access to the business's sensitive financial history.
