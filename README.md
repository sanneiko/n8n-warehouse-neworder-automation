# Warehouse Order Automation with n8n

An automated warehouse order processing workflow built with n8n, API integration, JavaScript, and Discord.

## Project Overview

This project demonstrates how to automate warehouse order processing using n8n.

The workflow retrieves order data from an external API, checks order statuses, routes data based on conditions, updates order records, calculates order statistics, and sends notifications to Discord.

## Workflow Architecture

![Workflow Overview](workflow%20screenshot.png)

### Workflow Steps

1. **Triggers** — starts the workflow manually or on a scheduled basis (every Monday at 9:00 AM).
2. **Get Data From Warehouse** — retrieves order data through an HTTP Request.
3. **Check Order Status** — checks whether an order has the `processing` status.
4. **Set Processing Data** — prepares order information for further processing.
5. **Upsert Orders** — creates or updates order records in an n8n Data Table.
6. **Calculate Booked Orders** — uses JavaScript to calculate the number and total value of orders received by this branch.
7. **Discord Notification** — sends a summary message to Discord.

## Technologies Used

- n8n
- HTTP Request
- REST API
- JavaScript
- n8n Data Tables
- Discord Integration
- Workflow Automation

## Key Features

- Manual and scheduled workflow execution
- API integration
- Conditional data routing
- Data processing with JavaScript
- Automated record creation and updates
- Discord notifications

## What I Learned

- Building automation workflows with n8n
- Working with HTTP requests and APIs
- Using conditional logic to route data
- Processing JSON data
- Writing JavaScript inside n8n Code nodes
- Integrating external services

## Project Files

- `warehouse-order-automation-public.json` — exported workflow configuration.
- `workflow screenshot.png` — workflow overview.

## Note

This is a portfolio demonstration project. API endpoints, credentials, and external service connections must be configured separately before execution.
