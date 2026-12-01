# CampusBites ERD (DBMS Assignment 1)

**Course:** DBMS and SQL Laboratory, REVA Academy for Corporate Excellence
**Student:** RollNo_Name

## Files
| File | Description |
|---|---|
| `RollNo_Name_ERD.pdf` | Rule table, ER diagram, validation table, questions and reflection |
| `RollNo_Name_ERD.drawio` | Editable diagram (open at app.diagrams.net or the draw.io desktop app) |
| `RollNo_Name_ERD_diagram.png` | Diagram image |

## Summary
10 entities (Restaurant, MenuItem, Customer, Address, Order, OrderItem, Rider, Payment, Rating, PromoCode),
one weak entity (OrderItem), one identifying relationship (Order contains OrderItem),
one M:N (Order - MenuItem via OrderItem), one unary relationship (Rider refers Rider)
and relationship attributes (Quantity, PriceAtOrderTime).

Notation: table-style crow's foot. Bar = mandatory, circle = optional, crow's foot = many.
No foreign keys are written inside any entity.
