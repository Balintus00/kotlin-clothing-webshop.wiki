## User management

### Goal of the function

Some features requires the user to authenticate itself. With the user management feature set the user can
- register
- log in
- log out
- modify its account
- access authenticated user only features

### Screens

The user management feature set contains the following screens:

1. [Unauthenticated Profile Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=149%3A362&mode=design&t=cVluMLpTdrbRFyFo-1)
    - Accessible from the top level navigation component
    - The user here receives the information, that it can authenticate itself
    - From here it can navigate to Login screen and Registration Screen

2. [Login screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=165%3A1737&mode=design&t=cVluMLpTdrbRFyFo-1)
    - Accessible from the Unauthenticated Profile Screen
    - The user can log in here
        - User needs to type its email address and password associated with its account
        - If the user adds wrong credentials, then a snackbar is displayed with this information
        - If the login process fails for any other reason, then a snackbar is displayed with a general message to share this information
        - The login button is only active, if the user fills the credential input fields
    - If the login process is successful, the user is navigated to Authenticated Profile Screen
    - The user can navigate back to Unauthenticated Profile Screen

3. [Registration screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=165%3A1869&mode=design&t=cVluMLpTdrbRFyFo-1)
    - Accessible from the Unauthenticated Profile Screen
    - The user can register here
        - The user needs to add its first name, last name, date of birth, username, email address, password
        - If the registration process fails with any input validation error (the input has invalid character, misses required character type, has wrong length, not unique), then a snackbar is displayed to the user with specific error message, and also on the related input field the error message is set
            - The error message is active until the user doesn't change its content from the previous wrong value. (If the user changes the wrong input value, and then changes back to the previous wrong value, then the error message must be displayed again on the input field.)
        - If the registration process fails for any other reason, then a snackbar is displayed with a general message to share this information
        - The registration button is only active, if the user fills every required input fields, and no input field contains such input value, that in the previous attempt deemed wrong
    - If the registration process is successful, the user is navigated to Authenticated Profile Screen
    - The user can navigate back to Unauthenticated Profile Screen

4. [Authenticated Profile Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=168%3A836&mode=design&t=cVluMLpTdrbRFyFo-1)
    - Accessible from the top level navigation component
    - The user can see its user data here (first name, last name, date of birth, username, email address)
    - The user can navigate from here to Modify Account Screen and Purchase History Screen

5. [Modify Account Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=171%3A2068&mode=design&t=cVluMLpTdrbRFyFo-1)
    - Accessible from the Authenticated Profile Screen
    - The user can modify its user data here
        - The user can modify its first name, last name, date of birth, username, email address or password
        - The user needs to also type its previous password
            - If wrong password is given, then the process should fail with appropriate error message
        - If the modification process fails with any input validation error, then a snackbar is displayed to the user with specific error message, and also on the related input field the error message is set
            - The error message is active until the user doesn't change its content from the previous wrong value. (If the user changes the wrong input value, and then changes back to the previous wrong value, then the error message must be displayed again on the input field.)
        - If the modification process fails for any other reason, then a snackbar is displayed with a general message to share this information
        - The modification button is only active, if the user fills the required "previous password" field and modifies at least 1 user date input field, and no input field contains such input value, that in the previous attempt deemed wrong
    - If the modification process is successful, the user is navigated to Authenticated Profile Screen, where the modified user details must be displayed
    - The user can navigate back to Authenticated Profile Screen

## Localization

### 1. Unauthenticated Profile Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |


### 2. Login Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |

### 3. Registration Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |

### 4. Authenticated Profile Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |

### 5. Modify Account Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |