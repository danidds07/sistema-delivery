**Português** | [English](README.en.md)

# Sistema de Delivery

<p><img alt="Java" src="https://img.shields.io/badge/language-Java-ED8B00?style=flat-square&labelColor=1B2632&logo=openjdk&logoColor=white"> <img alt="SQLite" src="https://img.shields.io/badge/database-SQLite-003B57?style=flat-square&labelColor=1B2632&logo=sqlite&logoColor=white"> <img alt="Swing" src="https://img.shields.io/badge/GUI-Swing-3767A8?style=flat-square&labelColor=1B2632"> <a href="LICENSE"><img alt="MIT license" src="https://img.shields.io/badge/license-MIT-8A6A3F?style=flat-square&labelColor=1B2632"></a></p>

Fiz este sistema para a disciplina de Programação Orientada a Objetos, entre março e abril de 2026. Ele simula um app de delivery com clientes, restaurantes com cardápio, entregadores e pedidos com vários itens. Começou só no terminal; depois acrescentei a interface gráfica em Swing, usando a mesma regra de negócio e o mesmo banco SQLite.

## O que dá para fazer

- cadastrar clientes, restaurantes (com os itens do cardápio) e entregadores;
- montar pedidos com vários itens a partir do cardápio de um restaurante;
- receber um entregador livre automaticamente em cada pedido;
- acompanhar o status do pedido: `REALIZADO`, `EM_PREPARO`, `EM_ENTREGA` e `ENTREGUE`;
- listar os pedidos com todos os detalhes;
- usar tudo isso pelo terminal ou pela interface gráfica.

Modelei as classes com herança, classes abstratas e enums e guardei tudo no SQLite via JDBC, então os dados continuam lá quando o programa fecha.

Tecnologias: Java | POO | SQLite | JDBC | Swing

## Como rodar

Antes, baixe o driver JDBC do SQLite (`sqlite-jdbc-3.45.3.0.jar`) e coloque na pasta `lib/`.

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

O `delivery.db` é criado na primeira execução.

## Estrutura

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
|-- bin/               # arquivos compilados
|-- delivery.db
|-- COMO_RODAR.txt
`-- README.md
```

Feito por [Daniel Augusto Silva](https://github.com/danidds07).
