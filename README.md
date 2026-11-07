# 🏢 Apartment Rental Management System

A JavaFX desktop application for managing apartment rentals – built as a team project for the **Database Systems** course at An-Najah National University.

## Features

- **Apartments** – browse all apartments, add new ones and view full details
- **Tenants** – list tenants, add new tenants and open a tenant profile
- **Payments** – record monthly rent payments and see each tenant's payment history
- Clean multi-window UI built with FXML and custom CSS (`tenants-style.css`)

## Tech stack

Java · JavaFX (FXML) · NetBeans (Ant build)

## Project structure

```
src/javaapp3/
├── JavaApp3.java                  # entry point
├── Apartments*  / AddApartment*   # apartment screens (FXML + controllers)
├── Tenants*     / AddTenant*      # tenant screens
├── TenantDetails*                 # tenant profile + payment history
└── RecordPayment*                 # record a rent payment
```

## Run

Open the project in **NetBeans** (with a JavaFX SDK configured) and run `JavaApp3`, or build it with Ant:

```bash
ant jar
java --module-path <path-to-javafx>/lib --add-modules javafx.controls,javafx.fxml -jar dist/JavaApp3.jar
```

## Team

Asma Nairat · Yamama Sawalma
