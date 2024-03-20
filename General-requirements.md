## Goal of the system

The primary goal of the system is to provide a modern clothing webshop functionality, and it should be built mostly using the [Kotlin](https://kotlinlang.org/) language. It's also really important to have a high quality solution, so attention should be paid for performance, reliability, security, scalability, usability, maintainability, compatibility.

## Usage of Material3

To improve usability [Material3](https://m3.material.io/) style is used to design user interfaces. Material3 design system's rules should be usually strictly followed. If the UI design differs from the advised solution of Material3, then it should be always documented with the reason of the deviation.

## Security

### Rate limiting on the backend

A client can send **maximum 100 request per minute to the backend.**

### Input validation

Input validation must take place always on the backend, and should take place on the client. Input validation must always take place on the backend, because the clients can't be trusted. The reason why it should take place on the frontend too, is to reduce the load on the backend somewhat.

## Client specific requirements

### Supported languages

The client must support English and Hungarian languages.

### Displaying dates

Currently all dates will be displayed in ISO date format.

### Password text fields

Every password text field must have a trailing icon, that can be used to hide/show the password.

### Waiting for long operations

When the client waits for long operation to finish, it shows displays a progress indicator, and blocks the user to do any action in the application.