# Library Web Application (MVP)

A web application for an online book catalog, purchasing, and renting. Developed as a Minimum Viable Product (MVP) for a library information system.

## Key Features
* **Book Catalog Management (CRUD):** View the list of books, add new editions, view detailed book pages, edit, and delete database records.
* **Authentication & Role-Based Access:** Protected catalog and user profile routes using Spring Security (`USER` and `ADMIN` roles) with `BCrypt` password encryption.
* **Web Interface:** Responsive UI built with Thymeleaf templates and Bootstrap.

## Tech Stack
* **Backend:** Java 11, Spring Boot 2.4 (Spring Web, Spring Data JPA, Spring Security)
* **Database:** MySQL
* **Frontend:** Thymeleaf, Bootstrap 4/5, HTML/CSS
* **Build Tool:** Maven

## Local Setup
1. Create a MySQL database named `db_library`.
2. Configure database credentials in `src/main/resources/application.properties`.
3. Run the application:
   `./mvnw spring-boot:run`
4. Default test accounts: `user1 / user1` and `admin / admin`.

---

# Веб-приложение «Онлайн-библиотека» (MVP)

Веб-приложение для онлайн-каталога, покупки и аренды книг. Разработано как прототип информационной системы библиотеки (MVP).

## Основная функциональность
* **Управление каталогом книг (CRUD):** просмотр списка книг, добавление новых изданий, просмотр детальной карточки, редактирование и удаление записей из базы данных.
* **Авторизация и разграничение прав:** защита разделов каталога и личного кабинета с помощью Spring Security (роли `USER` и `ADMIN`) и шифрованием паролей (`BCrypt`).
* **Веб-интерфейс:** адаптивная верстка на базе шаблонизатора Thymeleaf и фреймворка Bootstrap.

## Технологический стек
* **Backend:** Java 11, Spring Boot 2.4 (Spring Web, Spring Data JPA, Spring Security)
* **База данных:** MySQL
* **Frontend:** Thymeleaf, Bootstrap 4/5, HTML/CSS
* **Сборка:** Maven

## Запуск проекта локально
1. Создайте базу данных `db_library` в MySQL.
2. Укажите параметры подключения в `src/main/resources/application.properties`.
3. Запустите приложение командой:
   `./mvnw spring-boot:run`
4. Тестовые учетные записи для входа: `user1 / user1` и `admin / admin`.
