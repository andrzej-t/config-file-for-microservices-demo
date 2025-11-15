# Config File For Microservices Demo

This repository contains **only configuration files** for my `microservices-demo` application.  
The actual application code lives in a separate repository.

The microservices demo is a basic example of how to build a distributed system using **Java** and **Spring Boot**, with separate services collaborating to form a single application.

## Purpose

- Centralize configuration for all microservices in one place
- Keep configuration versioned and independent of service code
- Simplify deployment and updates by changing config without touching service implementations

## Project Structure

- `application.yml`  
  Shared / common configuration applied across services (e.g., default profiles, logging, common properties).

- `CatalogApplication.yml`  
  Configuration specific to the **Catalog** service (e.g., catalog endpoints, database settings, service-specific properties).

- `GatewayApplication.yml`  
  Configuration for the **API Gateway** service (e.g., routing rules, CORS, filters, gateway-specific settings).

- `InventoryApplication.yml`  
  Configuration for the **Inventory** service (e.g., stock handling, inventory-related data sources, scheduling).

- `ProductApplication.yml`  
  Configuration for the **Product** service (e.g., product data sources, product-related business properties).

## How It Fits Into the Microservices Demo

In the microservices demo:

- Each microservice is a **Spring Boot** application written in **Java**.
- These configuration files are externalized and mounted via config server, so services read them at startup.

This repository is meant to be referenced by the microservice applications, not run on its own.

## Notes

- This repository is **not** intended to contain application logic, controllers, entities, or business code.
- Treat this as the **single source of truth for configuration** for the microservices demo.
