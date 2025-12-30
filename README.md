# Veterinaria App

This project is a web application for managing a veterinary clinic, built with Angular CLI version 16.2.16. It provides functionalities for user authentication and client management.

## Project Summary

The application allows users to register and log in to the system. Once authenticated, they can access a "client" section to view and manage client information. The project also includes error handling for invalid routes.

## Application Flow

1.  **Login/Registration**: The application starts at the login page, which is the default route. From here, users can navigate to the registration page to create a new account.
2.  **Client Management**: After a successful login, the user is redirected to the `cliente` (client) page, where they can manage client information.
3.  **Error Handling**: If a user attempts to access a non-existent route, they will be redirected to a dedicated error page.

## How to Run

1.  **Install Dependencies**: Run `npm install` to install the required dependencies.
2.  **Development Server**: Run `ng serve` for a dev server. Navigate to `http://localhost:4200/`. The application will automatically reload if you change any of the source files.

## Build

Run `ng build` to build the project. The build artifacts will be stored in the `dist/` directory.

## Running unit tests

Run `ng test` to execute the unit tests via [Karma](https://karma-runner.github.io).
