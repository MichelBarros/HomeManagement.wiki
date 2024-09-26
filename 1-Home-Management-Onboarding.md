# System description
The purpose of home management project is building a solid and scalable platform to manage and control incomes, expenses and other home aspects.

The application allows users to create profiles in order to control and track incomes and expenses. After users sign up and create a profile, they can configure settings, add other members and begin to register data.

Settings to configure are the period of tracking, automatic bills creation with automatic payment or not, default and own categories and subcategories, among others.

Users can create scheduled and non-scheduled incomes or expenses. Incomes and expenses must be created as bills, which are compiled inside the period of tracking determined by users.

Scheduled bills are created with the purpose of been generated in a determined date by users. These bills are generated with open status, when user reports the payment it will be updated with close status. Non-scheduled bills can be created by users in any time by means of lists. Lists can be created by users before or during to do a purchase, these lists can be edited during the purchase with the price of each item and aditional items could be added. When the active list is updated user can close it and the list automatically is changed as a bill.

Bills could be of different types, incomes can be clasified as salary or aditional incomes and expeses as payments.

In case of a non-registered purchase user can create a list with all items and prices and this list could be closed in order to track it.

Users can access to the different reports generated with data of all bills related to the period of tracking.

# Requirements

## Non Functional
* Mobile application
* Web application (optional)
* Expose a REST API
* Persist data in a database

## Functional
* User sign up
* User invitations by E-mail
* Group profile creation
* Incomes and expenses registration
* Request of historical information
* Graphical representation of expenses and incomes by type

## Key components
* Mobile application
* Web application (optional)
* Authentication system

# Stack

## Banckend stack
* Java 11 (Modular project)
* Spring Boot
* MySQL 8.0
* Flyway (Database migration)
* Jdbc (Database access and query)
* Spring Batch
* Spring Security with OAuth2
* WebClient
* Swagger
* Docker and Docker Compose

> ### Testing
* Junit 5
* Jacoco
* Mockito

## Frontend stack
* HTML 5
* CSS
* JavaScript
* Vue.js

> ### Testing

## Mobile stack
* JavaFX Mobile
* Web client

> ### Testing

# Documentation
* Architecture documentation template arc42 https://arc42.org/overview
* API Rest design example https://eaminds.com/2018/03/09/disenando-productos-de-apis/