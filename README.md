# Enterprise E-Commerce Platform (DDD & CQRS)

An enterprise-grade, scalable E-Commerce backend built with **.NET 8** and **ASP.NET Core Web API**, architected using strict **Domain-Driven Design (DDD)** principles and **Onion Architecture**.

## 🚀 Key Architectural Features
- **Strict Onion / Clean Architecture:** Clear boundaries decoupling Core Domain from Infrastructure, Application, and Presentation layers.
- **Rich Domain Model:** Business invariants encapsulated within Aggregate Roots; state mutation strictly managed via domain methods and private setters.
- **Encapsulated Value Objects:** Immutable records for `Money`, `Address`, `Email`, `PhoneNumber`, and historical order snapshots (`AppliedCouponSnapshot`, `DiscountSnapshot`).
- **Domain Events:** Side-effects dispatched via events (`OrderPaidDomainEvent`, `ProductStockLowDomainEvent`, etc.).
- **CQRS Pattern:** Complete segregation between Commands (mutations) and Queries (`EShop.Query`) for optimized read performance.
- **Domain Policy Pattern:** Pluggable strategy patterns for dynamic calculations (e.g., `IShippingStrategy`).

## 🧱 Aggregates & Domain Entities
- `Order` & `OrderItem`: Order lifecycle state machine, validation, and snapshotting.
- `Cart`: Management of authenticated and anonymous guest carts.
- `Product`: Inventory, attributes, and stock threshold monitoring.
- `Customer`, `Payment`, `Shipment`, `Coupon`, `Membership`, `ProductComment`.

## 🛠 Tech Stack
- **Framework:** .NET 8 / ASP.NET Core Web API
- **Persistence:** Entity Framework Core (Code-First) & SQL Server
- **Authentication:** JWT Bearer with dynamic token validation
- **API Documentation:** Swagger / OpenAPI with Bearer Auth integration
