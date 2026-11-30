[Português](README.md) | **English**

# Delivery System

<p><img alt="Java" src="https://img.shields.io/badge/language-Java-ED8B00?style=flat-square&labelColor=1B2632&logo=openjdk&logoColor=white"> <img alt="SQLite" src="https://img.shields.io/badge/database-SQLite-003B57?style=flat-square&labelColor=1B2632&logo=sqlite&logoColor=white"> <img alt="Swing" src="https://img.shields.io/badge/GUI-Swing-3767A8?style=flat-square&labelColor=1B2632"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

Built this system for the Object-Oriented Programming course, between March and April 2026. It simulates a delivery app with customers, restaurants with menus, couriers and orders with several items. It started as a terminal app; later I added the Swing interface on top of the same business rules and the same SQLite database.

## What you can do

- register customers, restaurants (with their menu items) and couriers;
- build orders with several items from a restaurant's menu;
- get a free courier assigned to each order automatically;
- follow the order status: `REALIZADO`, `EM_PREPARO`, `EM_ENTREGA` and `ENTREGUE`;
- list orders with all their details;
- do all of this from the terminal or from the GUI.

Modeled the classes with inheritance, abstract classes and enums and stored everything in SQLite through JDBC, so the data is still there after the program closes.

Tech: Java | OOP | SQLite | JDBC | Swing

## How to run

First download the SQLite JDBC driver (`sqlite-jdbc-3.45.3.0.jar`) and put it in the `lib/` folder.

**Windows**
```powershell
javac -cp "lib/sqlite-jdbc-3.45.3.0.jar;src" -d bin src\Main.java src\client\*.java src\database\*.java src\deliveryman\*.java src\orders\*.java src\restaurant\*.java src\system\*.java src\users\*.java
java -cp "bin;lib/sqlite-jdbc-3.45.3.0.jar" Main
```

**Linux/Mac**
```bash
javac -cp "lib/sqlite-jdbc-3.45.3.0.jar:src" -d bin $(find src -name "*.java")
java -cp "bin:lib/sqlite-jdbc-3.45.3.0.jar" Main
```

`delivery.db` is created on the first run.

## Structure

```text
food-delivery-system/
|-- lib/
|   `-- sqlite-jdbc-3.45.3.0.jar
|-- src/
|   |-- Main.java
|   |-- client/
|   |   `-- Client.java
|   |-- database/
|   |   `-- Database.java
|   |-- deliveryman/
|   |   `-- Deliveryman.java
|   |-- orders/
|   |   |-- Order.java
|   |   `-- Status.java
|   |-- restaurant/
|   |   |-- Menu.java
|   |   `-- Restaurant.java
|   |-- system/
|   |   `-- AppSystem.java
|   `-- users/
|       `-- User.java
|-- bin/               # compiled files
|-- delivery.db
|-- COMO_RODAR.txt
`-- README.md
```

Made by [Daniel Augusto Silva](https://github.com/danidds07).
