# order-stock-service

Orders and stock reservation service. The goal: **never sell the last item twice**, even when many customers order it at the same moment.

> 🚧 **Planned.** There is no code here yet: this README describes the design goals. Development starts after [ledger-api](https://github.com/yuj11nn/ledger-api).

## Goals

- **No overselling**: parallel orders for the last item end with exactly one successful reservation.
- **Locking compared in practice**: optimistic and pessimistic locking, with race tests for both.
- **Expiring reservations**: unpaid items return to stock after a timeout.
- **Caching**: product reads go through Redis, while PostgreSQL stays the source of truth for stock.

## Planned stack

Java 21 · Spring Boot · PostgreSQL · Redis · Testcontainers
