# Stock-Trading-Order-Engine
Advanced Spring Boot Assignment – Stock Trading Order Engine

Project Overview:
Design and implement a backend trading engine similar to the core component of a stock trading
platform. The objective of this assignment is to build a robust backend capable of receiving buy and
sell orders, matching them based on price and quantity, executing trades, and maintaining an order
book. The system should simulate a simplified stock exchange where users can place buy and sell
orders. The engine will match compatible orders and generate trade executions. This assignment
focuses on backend architecture, transaction handling, concurrency management, and efficient
data processing. The implementation should follow enterprise backend development practices
using Spring Boot.

Business Scenario:
A trading platform allows users to trade stocks listed on the exchange. Users submit buy or sell
orders with a specified price and quantity. The trading engine processes incoming orders and
matches them with compatible orders already present in the order book. Example scenario: User A
places BUY order: 100 shares of ABC at n200 User B places SELL order: 100 shares of ABC at
n200 The system matches the orders and executes the trade. If partial quantities exist, the system
should partially match orders.

1.This project is a backend trading engine similar to a mini stock exchange. Users can:

Register accounts
View available stocks
Place BUY orders
Place SELL orders
Match orders automatically
Execute trades
View order history
View trade history
Cancel open orders
View market depth/order book

2. Project Architecture:
Controller Layer
↓
Service Layer
↓
Repository Layer
↓
Database

3. Technologies Used:

Java 17- Programming Language

Spring Boot 3 - Backend Framework

Spring Web - REST APIs

Spring Data JPA - Database Operations

Hibernate - ORM

MySQL - Database

Lombok - Reduce Boilerplate Code

Validation - Input Validation

Swagger OpenAPI - API Documentation

SLF4J + Logback - Logging

Maven - Dependency Management

Using API Endpoints:
• POST /users – Register a new user
• GET /stocks – List all stocks
• POST /orders/buy – Place buy order
• POST /orders/sell – Place sell order
• DELETE /orders/{id} – Cancel order
• GET /orders/user/{userId} – User order history
• GET /trades/stock/{symbol} – Recent trades for stock
• GET /orderbook/{symbol} – Current order book
 AURTHOR BY
 MOHAN
 DEVELOPER

