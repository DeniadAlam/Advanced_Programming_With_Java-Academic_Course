<img src=".github/cover.svg" alt="Three Spring Boot backends: inventory, SuperShop and student housing" width="100%">

# Three Spring Boot backends

Coursework for Advanced Programming with Java at AIUB. Each project goes a step further than the last, from an in-memory API to role-based security and SQL storage.

| Project | What it does | Built with |
| --- | --- | --- |
| [Inventory](assignment_1/Assignment%201) | Tracks stock, expiry dates and discounts, with a small web page | Spring Boot 2.7, Java 11 |
| [SuperShop](assignment_2/assignment_2/SuperShop_Enhanced) | An online shop API with carts, orders and invoices | Spring Boot 3.5, Java 17, PostgreSQL |
| [Student housing](project/Project/accommodation) | Room booking, reviews and room swaps for students | Spring Boot 3.5, Java 17, MySQL |

## Inventory

Add products and see which are expiring or expired. Reports give stock value by category and discounted products. Data stays in memory, so there is no database to set up.

```bash
cd "assignment_1/Assignment 1"
mvn spring-boot:run
```

Then open `http://localhost:8080`.

## SuperShop

- Sign-in with JSON Web Tokens and separate admin and user roles
- Wishlists that move into a cart, carts that become orders, and an invoice for each order
- Admin reports for monthly sales, expiring stock and totals by category
- Request logging through Spring AOP

It needs a PostgreSQL database named `superShop-management`. Set your own login in `application.properties`, then run `mvn spring-boot:run`.

## Student housing

- Registration, sign-in, profile updates and password reset by email
- Room availability and booking
- Reviews with an average rating for each room
- Room swap requests that can be approved or turned down
- Accommodation history for each student

It uses Spring JDBC with MySQL. Create a database named `student_accommodation` and set your own login in `application.properties`. Email needs two environment variables, `MAIL_USERNAME` and `MAIL_PASSWORD`.
