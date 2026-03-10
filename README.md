# Event Driven Architecture - FoodDelivery Platform

Practical assignment about Event Based Systems Design.

This document proposes an event driven architecture for the FoodDelivery platform in order to reduce coupling between services and improve scalability and resilience.

---

# System Overview

FoodDelivery is a platform that connects customers, restaurants and delivery drivers.

The system is composed of multiple services:

Order Service  
Inventory Service  
Payment Service  
Delivery Service  
Notification Service  

In the previous architecture, OrderService directly called other services.  
This created tight coupling and made the system fragile.

The proposed solution uses an **Event Driven Architecture**.

---

# PART 1: DOMAIN EVENTS

## EVENT 1: OrderCreated

eventId: evt-101  
eventType: "OrderCreated"  
timestamp: "2026-03-09T10:30:00Z"  
aggregateId: order-1001  

payload:

```
{
  "orderId": "order-1001",
  "customerId": "cust-501",
  "customerName": "Ana Lopez",
  "deliveryAddress": {
    "street": "Av Libertador 1234",
    "city": "Buenos Aires",
    "zipCode": "1425"
  },
  "restaurantId": "rest-22",
  "items": [
    {
      "itemId": "pizza01",
      "name": "Mozzarella Pizza",
      "quantity": 1,
      "price": 12
    },
    {
      "itemId": "drink02",
      "name": "Coca Cola",
      "quantity": 2,
      "price": 3
    }
  ],
  "deliveryFee": 5,
  "taxes": 2,
  "total": 25
}
```

metadata

```
{
  "correlationId": "corr-order-1001",
  "causationId": null,
  "userId": "cust-501"
}
```

---

## EVENT 2: StockReserved

eventId: evt-102  
eventType: "StockReserved"  
timestamp: "2026-03-09T10:30:02Z"  
aggregateId: order-1001  

payload

```
{
  "orderId": "order-1001",
  "restaurantId": "rest-22",
  "reservedItems": [
    { "itemId": "pizza01", "quantity": 1 },
    { "itemId": "drink02", "quantity": 2 }
  ]
}
```

metadata

```
{
  "correlationId": "corr-order-1001",
  "causationId": "evt-101",
  "service": "InventoryService"
}
```

---

## EVENT 3: PaymentProcessed

eventId: evt-103  
eventType: "PaymentProcessed"  
timestamp: "2026-03-09T10:30:04Z"  
aggregateId: order-1001  

payload

```
{
  "orderId": "order-1001",
  "paymentId": "pay-900",
  "method": "card",
  "amount": 25,
  "currency": "USD",
  "status": "APPROVED"
}
```

metadata

```
{
  "correlationId": "corr-order-1001",
  "causationId": "evt-102",
  "service": "PaymentService"
}
```

---

## EVENT 4: DeliveryAssigned

eventId: evt-104  
eventType: "DeliveryAssigned"  
timestamp: "2026-03-09T10:30:06Z"  
aggregateId: order-1001  

payload

```
{
  "orderId": "order-1001",
  "deliveryId": "del-700",
  "driverId": "driver-88",
  "estimatedTime": "25 minutes",
  "routeDistance": "4.2 km"
}
```

metadata

```
{
  "correlationId": "corr-order-1001",
  "causationId": "evt-103",
  "service": "DeliveryService"
}
```

---

## EVENT 5: OrderConfirmed

eventId: evt-105  
eventType: "OrderConfirmed"  
timestamp: "2026-03-09T10:30:08Z"  
aggregateId: order-1001  

payload

```
{
  "orderId": "order-1001",
  "status": "CONFIRMED",
  "estimatedDeliveryTime": "25 minutes",
  "restaurantId": "rest-22",
  "driverId": "driver-88"
}
```

metadata

```
{
  "correlationId": "corr-order-1001",
  "causationId": "evt-104",
  "service": "OrderService"
}
```

---

## Why include full address in OrderCreated?

Including the full delivery address avoids synchronous calls to another service.  
All services that need this information can consume it directly from the event.

---

## Why correlationId is important

correlationId links all events belonging to the same business transaction.  
This allows distributed tracing across microservices.

---

## Why events must be immutable

Events represent facts that already happened.  
Changing them would break event history and system auditability.

---

# PART 2: ORCHESTRATION VS CHOREOGRAPHY

## SOLUTION A: ORCHESTRATION

Coordinator component: OrderOrchestrator

Flow:

1 OrderCreated received  
2 Orchestrator asks InventoryService to validate stock  
3 If stock available reserve items  
4 Call PaymentService  
5 If payment succeeds call DeliveryService  
6 Assign driver  
7 Notify customer and restaurant  

Compensation

If payment fails → release reserved stock  

If no driver found in 15 minutes → cancel order and refund payment  

Advantages

Centralized control  
Easy debugging  
Clear business workflow  

Disadvantages

Single point of failure  
Less flexible architecture  
Coordinator can become complex  

---

## SOLUTION B: CHOREOGRAPHY

Event Flow

OrderCreated  
→ InventoryService verifies stock  

InventoryService publishes  
StockReserved  

PaymentService listens to StockReserved  

PaymentService publishes  
PaymentProcessed  

DeliveryService listens to PaymentProcessed  

DeliveryService publishes  
DeliveryAssigned  

NotificationService listens and sends updates  

Compensation

If PaymentFailed is published

InventoryService releases stock  
OrderService publishes OrderCancelled  

Advantages

Loose coupling  
High scalability  
Easy to add new services  

Disadvantages

Harder debugging  
Distributed business logic  
Event flow harder to understand  

---

## FINAL RECOMMENDATION

Hybrid architecture.

Use choreography for service interactions and orchestration for critical flows such as payments and cancellations.

This balances scalability with operational control.

---

# PART 3: EVENTUAL CONSISTENCY

## Immediate User Response

HTTP Code

202 Accepted

Message

"Your order is being processed"

Response data

orderId  
initialState: PENDING  
trackingUrl: /orders/order-1001/status  

---

## Order States

Initial

PENDING

Intermediate

STOCK_VALIDATION  
STOCK_RESERVED  
PAYMENT_PROCESSING  
DELIVERY_ASSIGNMENT  

Final

CONFIRMED  
CANCELLED  

State transitions

PENDING → STOCK_VALIDATION (OrderCreated)

STOCK_VALIDATION → STOCK_RESERVED (StockReserved)

STOCK_RESERVED → PAYMENT_PROCESSING (PaymentStarted)

PAYMENT_PROCESSING → DELIVERY_ASSIGNMENT (PaymentProcessed)

DELIVERY_ASSIGNMENT → CONFIRMED (DeliveryAssigned)

STOCK_VALIDATION → CANCELLED (StockReservationFailed)

PAYMENT_PROCESSING → CANCELLED (PaymentFailed)

---

## User Notification

Notification channels

Email  
Push notification  
WebSocket updates  

Content

orderId  
current status  
estimated delivery time  
driver information  

Timing

Immediately when the order reaches a final state.

---

# Synchronous vs Asynchronous Comparison

## Synchronous REST

Advantages

Simple implementation  
Immediate result  
Easy debugging  

Disadvantages

Slow response time  
Tight coupling  
Single service failure blocks the process  

User response time

5 to 10 seconds

If InventoryService is down

Order creation fails.

---

## Event Driven Asynchronous

Advantages

Fast response  
High scalability  
Better fault tolerance  

Disadvantages

Eventual consistency  
Harder monitoring  
More complex architecture  

User response time

Around 200 ms

If InventoryService is down

Order remains in pending state until service recovers.

---

# Event Flow Diagram

Customer  
  │  
  ▼  
OrderService  
  │ publishes  
  ▼  
OrderCreated  
  │  
  ▼  
InventoryService  
  │ publishes  
  ▼  
StockReserved  
  │  
  ▼  
PaymentService  
  │ publishes  
  ▼  
PaymentProcessed  
  │  
  ▼  
DeliveryService  
  │ publishes  
  ▼  
DeliveryAssigned  
  │  
  ▼  
NotificationService