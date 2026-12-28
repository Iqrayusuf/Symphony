# Symphony: Online Music Store

A Java web application for a music store, with separate areas for customers, artists, music and payments.

**Built with:** Java Servlets, JSP, MySQL, Apache Tomcat, HTML/CSS

## Features

- **Customers:** register, log in, update and delete an account
- **Artists:** register, log in, update and delete a profile
- **Music:** upload, view, update and delete tracks
- **Payments:** add, view, update and delete payment records

## Structure

```
OOP/src/main/java/com/customer   customer accounts
OOP/src/main/java/com/artist     artist accounts
OOP/src/main/java/com/music      music catalogue
OOP/src/main/java/com/payment    payment records
OOP/src/main/webapp              JSP pages
```

## Run it

1. Import the `OOP` folder into Eclipse as a Dynamic Web Project with Tomcat 9.
2. Create the `musicstore` database using `Online Musicstore Database Structure.txt`. Replace the single quotes around table and column names with backticks first.
3. `updateDelete.java` connects to a database called `musicdb`. Change it to `musicstore`, which holds the `album` table.
4. Set your own database username and password in the `DBConnect` classes, `DBConnectionManager.java` and `updateDelete.java`.
5. Run the project on the server.

## What I'd improve

This was an early coursework project. Some of the SQL, including the artist login, is built by joining strings, which allows SQL injection, and passwords and card details are stored as plain text. Today I'd use `PreparedStatement` everywhere, hash the passwords and never store card numbers.
