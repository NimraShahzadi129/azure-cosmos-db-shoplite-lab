# Azure Cosmos DB – ShopLite Product Catalogue

## Project Overview
This project demonstrates hands-on experience with **Azure Cosmos DB for NoSQL** by building a sample product catalogue for an e-commerce application called ShopLite.

The lab was completed using the Azure Portal and covers database creation, JSON document management, SQL-like queries, Request Unit (RU) analysis, and account configuration.

## Azure Services & Concepts
- Azure Cosmos DB for NoSQL
- Database and container creation
- Partition key (`/category`)
- JSON document insertion and updates
- SQL-like query execution
- Request Units (RUs) and query performance
- Global distribution
- Consistency levels
- Keys and backup settings
- Azure Monitor metrics

## Lab Implementation

### 1. Database Setup
- Created a Cosmos DB account.
- Created database: `ShopLiteDB`
- Created container: `Products`
- Configured partition key: `/category`

### 2. Product Catalogue
Added seven sample products from different categories, including Electronics, Clothing, Footwear, Stationery, and Furniture.

### 3. Query Execution
Executed five queries to retrieve products, filter by category and price, count available products, and search arrays.

### 4. RU Analysis

| Query | Request Charge |
|---|---:|
| Q1 – Retrieve all products | 2.35 RUs |
| Q2 – Filter Electronics | 2.87 RUs |
| Q3 – Filter and sort by price | 2.93 RUs |
| Q4 – Count in-stock products | 2.92 RUs |
| Q5 – Search product sizes | 2.82 RUs |

*RU charges are observations from this lab execution.*

### 5. Account Exploration
Explored global distribution, consistency settings, account keys, backup configuration, and request metrics.

## Screenshots & Documentation
- Lab screenshots are available in this repository.
- Detailed step-by-step documentation is provided in the Word lab manual.

## Key Learnings
- Understanding NoSQL databases and JSON documents.
- Working with databases, containers, and partition keys.
- Writing SQL-like queries in Cosmos DB.
- Understanding Request Units and query costs.
- Exploring consistency, availability, and global distribution.

## Tools Used
- Microsoft Azure Portal
- Azure Cosmos DB for NoSQL

## Author
**Nimra Shahzadi**

BS Information Technology | University of the Punjab

Cloud Computing Trainee | PSEB Training Program, Arfa Software Technology Park, Lahore

GitHub: [NimraShahzadi129](https://github.com/NimraShahzadi129)
