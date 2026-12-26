# 📊 Data Modeling in Power BI | From Raw Excel to Star Schema

## 📌 Project Overview

This project focuses on transforming a complex, multi-sheet Excel workbook into a structured and optimized **Power BI data model using Star Schema architecture**.

Starting with 23 raw Excel sheets, I worked on data cleaning, transformation, normalization, relationship building, DAX, and Row-Level Security (RLS).

**The primary objective was to build a well-structured data model — not a dashboard.**

## 🛠️ Tools & Technologies

| Tool / Technology        | Purpose                                   |
| ------------------------ | ----------------------------------------- |
| Power BI Desktop         | Data modeling and relationship management |
| Power Query              | Data cleaning and transformation          |
| DAX                      | Measures and calculations                 |
| Star Schema              | Fact and dimension table design           |
| Row-Level Security (RLS) | Region-based data access                  |
| Microsoft Excel          | Raw dataset                               |

## 📂 Repository Structure

```text
Data-Modeling-Power-BI/
│
├── Dataset.xlsx
├── DataModel.pbix
│
├── images/
│   ├── model_before.png
│   └── model_after.png
│
└── README.md
```

## 📊 Data Overview

The source workbook contains **23 Excel sheets** covering multiple business areas.

| Business Area       | Source Tables                                                          |
| ------------------- | ---------------------------------------------------------------------- |
| Sales               | ORDERS_2025, ORDERS_2026, order_line_items, dim_order, sales_targets   |
| Billing             | INVOICES, invoice_lines, payments, exchange_rates                      |
| Logistics           | shipments, Sheet1, inventory                                           |
| Customer            | CUST_MASTER, customer_contacts, user_details, Address, cities, regions |
| Product & Marketing | products, subcategories, CAMPAIGN_LOG, campaign_skus                   |
| Security            | security                                                               |

## 🖼️ Before vs After | Data Model

### Before Data Modeling

<img width="1365" height="822" alt="Before" src="https://github.com/user-attachments/assets/4147bb77-44d3-42c0-b927-bf7a3bdad841" />

### After Data Modeling

<img width="1681" height="726" alt="After" src="https://github.com/user-attachments/assets/0e811fd5-9a69-47eb-94ba-1e53e7196465" />

## 🔐 Row-Level Security (RLS)

Implemented region-based Row-Level Security using the `security` sheet.

**Security Logic:**

- The security table maps user email addresses to their respective regions.
- Users can be restricted to accessing data associated with their assigned region.
- RLS can be tested through Power BI Desktop's **Modeling → View as** option.

## 🎯 Key Learnings

Through this project, I gained practical experience in:

- Power Query data transformation techniques.
- Star Schema architecture and data modeling.
- Fact and dimension table creation.
- Data normalization and restructuring.
- Managing relationships between tables.
- DAX calculations and measures.
- Implementing Row-Level Security.
- Handling complex, multi-sheet Excel datasets.

---

## 📌 Project Note

This project was developed for learning and practical skill development, with a primary focus on Power BI data modeling rather than dashboard development.
