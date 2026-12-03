# 🏡 PropNest Realty 360
### Salesforce-Based Real Estate Management System

PropNest Realty 360 is a Salesforce-based real estate management system designed to simplify property management, unit tracking, customer bookings, payment processing, and property quotations.

The project uses Salesforce CRM and automation tools to improve real estate business operations and maintain organized property-related information.

## 📌 Project Overview

Managing properties, units, customer bookings, and payments manually can be time-consuming and difficult to track.

PropNest Realty 360 provides a centralized Salesforce platform to manage these activities, automate important business processes, and generate useful reports.

## 🎯 Objectives

- Centralize property and unit information.
- Manage customer bookings efficiently.
- Track payments and payment milestones.
- Generate property quotations.
- Automate booking and payment-related activities.
- Monitor business performance through reports and dashboards.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Salesforce Lightning Experience]
    A --> B[Property Management]
    A --> C[Unit Management]
    A --> D[Booking Management]
    A --> E[Payment Management]
    A --> F[Payment Milestones]
    A --> G[Property Quotes]
    B --> H[Salesforce Database]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Flows and Automation]
    I --> J[Reports and Dashboard]
```

## 🚀 Main Modules

| Module | Description |
|---|---|
| Property Management | Stores property details and project information |
| Unit Management | Tracks unit numbers, floors, area, prices, and availability |
| Booking Management | Manages customer property bookings |
| Payment Management | Records payment amounts, dates, methods, and status |
| Payment Milestone | Tracks payment schedules and due dates |
| Property Quote | Manages quotations, discounts, and final prices |

## ⚙️ Salesforce Automation

The project includes Salesforce Record-Triggered Flows and scheduled automation.

1. **Booking Confirmation Automation:** Updates the related unit status to Booked when a booking is confirmed.
2. **Booking Cancellation Automation:** Makes the related unit Available when a booking is cancelled.
3. **Discount Approval Automation:** Sets the discount approval status to Pending when the discount exceeds 10%.
4. **Payment Completion Automation:** Automatically fills the payment date when a completed payment has no payment date.
5. **Payment Milestone Overdue Automation:** Configured to update overdue milestone statuses through a scheduled path.

## 📊 Reports and Dashboard

The project includes reports for:

- PropNest Booking Summary
- PropNest Payment Summary
- PropNest Property Quote Summary
- PropNest Payment Milestone Summary

**PropNest Realty Dashboard** provides a centralized view of important project information through dashboard components.

## 🛠️ Technologies Used

- Salesforce CRM
- Salesforce Lightning Experience
- Salesforce Object Manager
- Salesforce Flow Builder
- Salesforce Reports and Dashboards
- Salesforce CLI
- Visual Studio Code
- Git and GitHub

## 📂 Project Structure

```text
PropNest-Realty-360/
│
├── config/
├── force-app/
│   └── main/
│       └── default/
│           ├── flows/
│           ├── objects/
│           ├── applications/
│           └── tabs/
│
├── manifest/
├── scripts/
├── .vscode/
├── .gitignore
├── sfdx-project.json
├── package.json
└── README.md
```

## 💻 Installation and Setup

### Prerequisites

- Salesforce Developer Edition account
- Visual Studio Code
- Salesforce CLI
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Subhani-sk/PropNest-Reality--360.git
```

### Step 2: Open the Project

```bash
cd PropNest-Reality--360
code .
```

### Step 3: Connect Salesforce Org

```bash
sf org login web --alias PropNestOrg --set-default
```

### Step 4: Review and Deploy Metadata

Review the metadata and automation in your Salesforce project before deployment.

```bash
sf project deploy start --source-dir force-app --target-org PropNestOrg
```

## 🔮 Future Enhancements

- Advanced property search and filtering.
- Customer notifications and email integration.
- Improved payment tracking.
- Enhanced analytics and reporting.
- AI-based property recommendations.

## 👨‍💻 Developer

**Project Name:** PropNest Realty 360  
**Project Type:** Salesforce CRM Project  
**Platform:** Salesforce Developer Edition

## 🔗 GitHub Repository

[PropNest Realty 360 – GitHub](https://github.com/Subhani-sk/PropNest-Reality--360)

