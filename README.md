# Manga Odyssey: manga store in Java

![Java](https://img.shields.io/badge/Java%2017-ED8B00?logo=openjdk&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

A desktop app for a manga store, with a shop for customers and an admin area. Built with Java Swing and MySQL.

## Features

**Customers**
- Search by title or browse by genre (action, comedy, fantasy, horror, science)
- Collect manga in a basket and check out with name, address and contact details
- Stock goes down with every order

**Admins**
- Add, change and delete manga and customers
- View orders and their items

## How it is built

| Classes | Role |
|---|---|
| `Main_page`, `manga_search`, `Results_page` | Start page, genres and search |
| `Customer_buying`, `Chechout_page` | Basket and checkout |
| `Admin_*`, `admin_customer_orders_page` | Admin login and management pages |
| `Manga`, `OrderItem` | Data classes |

```mermaid
erDiagram
    customer ||--o{ orders : places
    orders ||--|{ order_items : contains
    manga ||--o{ order_items : "is ordered in"
    customer { int customer_id  string first_name  string last_name  string email  string phone  string address }
    manga { int Manga_id  string Title  string Author  string Genre  double Price  int Stock  string Image_path }
    orders { int order_id  int customer_id  date order_date  double total_amount }
    order_items { int order_item_id  int order_id  int manga_id  int quantity  double price }
    admin { string admin_username  string admin_password }
```

## Evaluation

- **Works well:** the whole path from search to order is there, and the search uses prepared statements, which protects against SQL injection.
- **Passwords are stored as plain text** and compared directly. They should be hashed, for example with bcrypt.
- **The connection is repeated in almost every class.** One shared class for the connection and queries would remove a lot of duplicate code.
- **The database login is in the code** (`root` without a password). That is fine on a local machine, but nowhere else.

## Run it

1. Start MySQL and create a database named `manga_store` with the tables above. There is no SQL script in the repository; the columns come from the queries in the code.
2. Import the project into Eclipse (Java 17)
3. Add [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/) to the build path. The stored path points to a local drive.
4. Run `Main_page.java`
