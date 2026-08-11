# n8n L1 — Exercise 2: Sales Reporting Automation

## 📌 Exercise

This project is based on **Exercise 2 from the n8n Level 1 course**.

### Scenario

Nathan is back.

After his first workflow automation impressed his manager, Nathan was given more responsibility. He now has access to all of the company's sales data and is responsible for creating two reports:

* A **regional sales report**
* An **order price report**

The reports use data from different sources and come in different formats, making the process time-consuming and prone to manual errors.

The goal is to automate this reporting process using **n8n**.

---

## 🎯 Objective

The automation consists of three separate workflows that work together to handle the reporting process and monitor for failures.

The overall process is:

1. Retrieve order data from the company warehouse and combine it with customer data.
2. Calculate order totals and sort the data.
3. Generate a European sales report as a CSV file.
4. Aggregate sales data by region and send a summary to the team.
5. Monitor the reporting workflow for errors and notify the team if something goes wrong.

---

## 🔄 Workflows

This project contains **three n8n workflows**.

---

### 1. Merging Customer Data

This workflow combines customer information from the `customers` Data Table with country information from the n8n Academy Countries API.

The workflow fills in missing:

* Region
* Subregion

This creates a more complete customer dataset that can be used by the reporting workflow.

#### Workflow

![Merging Customer Data](screenshots/MergingData.png)
![Merging Customer Data](screenshots/GeneratingReports.png)
![Merging Customer Data](screenshots/MonitorReportErrors.png)

---

### 2. Generating Reports

This workflow retrieves order data, combines it with the customer data, calculates order totals, and generates the required reports.

The workflow branches into two reporting paths:

#### European Sales Report

European sales are filtered and generated as a CSV file. The resulting report is uploaded to the reporting endpoint.

#### Regional Summary

Sales data is aggregated by region and the summary is sent to the team through a webhook.

#### Workflow

![Generating Reports](screenshots/02-generating-reports.png)

---

### 3. Monitoring Workflow Errors

This workflow is configured as an **Error Workflow**.

It monitors the reporting workflow for production execution errors and sends a notification to the team when something goes wrong.

This provides a basic monitoring and alerting mechanism for the automation.

#### Workflow

![Monitoring Workflow Errors](screenshots/03-monitoring-workflow-errors.png)

---

## 🏗️ Overall Architecture

```text
                 ┌─────────────────────────┐
                 │  Customer Data Table    │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │  1. Merging Customer    │
                 │       Data Workflow     │
                 └────────────┬────────────┘
                              │
                              ▼
                 ┌─────────────────────────┐
                 │     Customer Data       │
                 └────────────┬────────────┘
                              │
                              │
┌────────────────┐            ▼
│  Order Data    │───► ┌──────────────────────┐
│    Warehouse   │     │ 2. Generating Reports│
└────────────────┘     └──────────┬───────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
          ┌──────────────────┐        ┌──────────────────┐
          │ European Sales   │        │ Regional Summary │
          │ Report (CSV)     │        │    via Webhook   │
          └──────────────────┘        └──────────────────┘

                         Production Error
                                │
                                ▼
                   ┌─────────────────────────┐
                   │ 3. Monitoring Workflow  │
                   │         Errors          │
                   └────────────┬────────────┘
                                │
                                ▼
                         Team Notification
```

---

## 🛠️ n8n Concepts Used

This exercise demonstrates several n8n concepts, including:

* Data Tables
* HTTP/API requests
* Header Authentication
* Combining data from different sources
* Data transformation
* Filtering
* Calculations
* Sorting
* Aggregation
* CSV generation
* Webhooks
* Branching workflows
* Error Workflows
* Workflow monitoring
* Production error handling

---

## 📋 Prerequisites

To recreate these workflows, the following are required.

### Customers Data Table

A `customers` Data Table needs to be created from the provided `customers.csv` file.

In n8n:

1. Open **Data Tables** from the left panel.
2. Select **Import from CSV**.
3. Import the provided `customers.csv` file.
4. Name the table:

```text
customers
```

### Header Auth Credentials

The workflows require a Header Auth credential with:

```text
Name: x-assessment-id
Value: <your unique assessment ID>
```

The assessment ID should be configured directly in n8n.

**Do not store credentials or the assessment ID in this repository.**

---

## 📁 Repository Structure

```text
n8n-l1-exercise-2-sales-reporting/
│
├── README.md
├── .gitignore
│
├── workflows/
│   ├── 01-merging-customer-data.json
│   ├── 02-generating-reports.json
│   └── 03-monitoring-workflow-errors.json
│
└── screenshots/
    ├── 01-merging-customer-data.png
    ├── 02-generating-reports.png
    └── 03-monitoring-workflow-errors.png
```

---

## 🚀 How to Use

1. Clone this repository.
2. Open your n8n instance.
3. Import the workflow JSON files from the `workflows/` directory.
4. Create the required `customers` Data Table.
5. Configure the required Header Auth credentials.
6. Configure any required API endpoints and webhook connections.
7. Test the workflows.
8. Configure the error workflow for the reporting workflow.
9. Activate the workflows when everything is working correctly.

---

## 🔐 Credentials & Security

Credentials and sensitive information are **not included** in this repository.

This includes:

* Assessment IDs
* API credentials
* Authentication tokens
* Webhook secrets
* Passwords
* Other sensitive configuration

These values should be configured directly inside n8n.

---

## 📚 Course

**n8n Level 1 — Exercise 2**

This repository contains my implementation of the Exercise 2 workflows for learning and practice purposes.

### Workflows included

| #  | Workflow                   | Purpose                                     |
| -- | -------------------------- | ------------------------------------------- |
| 01 | Merging Customer Data      | Combines customer and country data          |
| 02 | Generating Reports         | Creates European and regional sales reports |
| 03 | Monitoring Workflow Errors | Handles reporting workflow failures         |

---

## 📌 Key Takeaway

This exercise demonstrates how multiple n8n workflows can work together to automate a larger business process.

Instead of manually combining datasets, generating reports, sending summaries, and checking for failures, n8n can orchestrate the entire process and provide automated error monitoring.