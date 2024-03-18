## Requirements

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
    - The user can log out from here using the trailing icon on the top app bar of the screen

5. [Modify Account Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=171%3A2068&mode=design&t=cVluMLpTdrbRFyFo-1)
    - Accessible from the Authenticated Profile Screen
    - The user can modify its user data here
        - The user can modify its first name, last name, date of birth, username, email address or password
        - The user needs to also enter its current password
            - If wrong password is given, then the process should fail with appropriate error message
        - The first name, last name, date of birth, username, email address fields are prefilled with its current values
        - The password and current password field is empty
        - If the modification process fails with any input validation error, then a snackbar is displayed to the user with specific error message, and also on the related input field the error message is set
            - The error message is active until the user doesn't change its content from the previous wrong value. (If the user changes the wrong input value, and then changes back to the previous wrong value, then the error message must be displayed again on the input field.)
        - If the modification process fails for any other reason, then a snackbar is displayed with a general message to share this information
        - The modification button is only active, if the user fills the required "previous password" field and modifies at least 1 user date input field, and no input field contains such input value, that in the previous attempt deemed wrong
    - If the modification process is successful, the user is navigated to Authenticated Profile Screen, where the modified user details must be displayed
    - The user can navigate back to Authenticated Profile Screen

### Additional requirements

- After the user logged in, its session will stay valid until one week passes after the authentication. After one week, when the user tries to initiate an operation, that requires it to be authenticated, or when it navigates to the profile screen, or when it starts the application, the user is informed using a [dialog](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=168%3A730&mode=design&t=935uPaR0RyTWpmYj-1) that is sessions is expired, and it need to authenticate itself again. After closing the dialog, the user is navigated to the login screen, and from there can navigate to two destination depending on what it does next:
1. If the user successfully reauthenticate itself, it is navigated to authenticated profile screen.
2. If the user navigates back, it is navigated to unauthenticated profile screen.

### Data attributes

```mermaid
erDiagram
    USER {
        string username PK "Can contain letters of Hungarian ABC (that includes English ABC). Can contain numbers. At least 3, maximum 64 characters long."
        string email UK "It contains a single @ character. It doesn't contain null bytes, backtick and single or double quotes. The domain part contains only letters, number, hyphens and periods (.). The local part (before the @ delimiter) contains maximum 63 characters, and the total length can be maximum 254 character long."
        string password "Can contain any printable Unicode character. At least 12 and maximum 64 characters long."
        string firstName "Can contain letters of Hungarian ABC (that includes the English ABC). At least 3 and maximum 64 characters long."
        string lastName "Can contain letters of Hungarian ABC (that includes the English ABC) and the following characters: -'. At least 3 and maximum 64 characters long."
        string dateOfBirth "Earliest possible value is 1900 January 1, last possible value is 8 years before current UTC+0 date"
    }
```

### Localization

#### 1. Unauthenticated Profile Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| unauthenticated_profile_screen_title | Register or sign in to access more features! | Regisztrálj vagy jelentkezz be, hogy hozzáférj minden funkcióhoz! |
| unauthenticated_profile_screen_description | After signing in, you can buy articles, and see your order history. | Bejelentkezés után vásárolhatsz ruhacikkeket, és megnézheted a vásárlási előzményeid.
| unauthenticated_profile_screen_login_button_text | Login | Bejelentkezés |
| unauthenticated_profile_screen_registration_button_text | Register | Regisztráció |


#### 2. Login Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| login_screen_top_app_bar_title | Login | Bejelentkezés |
| login_screen_email_text_field_label | Email | Email |
| login_screen_password_text_field_label | Password | Jelszó |
| login_screen_login_button_text | Login | Bejelentkezés |

#### 3. Registration Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| registration_screen_top_app_bar_title | Registration | Regisztráció |
| registration_screen_first_name_text_field_label | First name | Keresztnév |
| registration_screen_last_name_text_field_label | Last name | Vezetéknév (Családnév) |
| registration_screen_date_of_birth_text_field_label | Date of birth | Születési dátum |
| registration_screen_username_text_field_label | Username | Felhasználónév |
| registration_screen_email_text_field_label | Email | Email |
| registration_screen_password_text_field_label | Password | Jelszó |
| registration_screen_registration_button_text | Register | Regisztráció |

#### 4. Authenticated Profile Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| authenticated_profile_screen_top_app_bar_title | Profile | Profil |
| authenticated_profile_screen_first_name_user_attribute | First name | Keresztnév |
| authenticated_profile_screen_last_name_user_attribute | Last name | Vezetéknév (Családnév) |
| authenticated_profile_screen_date_of_birth_user_attribute | Date of birth | Születési dátum |
| authenticated_profile_screen_username_user_attribute | Username | Felhasználónév |
| authenticated_profile_screen_email_user_attribute | Email | Email |
| registration_screen_modify_account_button_text | Modify account | Felhasználói fiók módosítása |
| registration_screen_purchase_history_button_text | Purchase history | Vásárlási előzmények |


#### 5. Modify Account Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| modify_account_screen_top_app_bar_title | Modify account | Felhasználói fiók módosítása |
| modify_account_screen_first_name_text_field_label | First name | Keresztnév |
| modify_account_screen_last_name_text_field_label | Last name | Vezetéknév (Családnév) |
| modify_account_screen_date_of_birth_text_field_label | Date of birth | Születési dátum |
| modify_account_screen_username_text_field_label | Username | Felhasználónév |
| modify_account_screen_email_text_field_label | Email | Email |
| modify_account_screen_password_text_field_label | Password | Jelszó |
| modify_account_screen_current_password_text_field_label | Current password | Jelenlegi jelszó |
| modify_account_screen_registration_button_text | Modify account | Módosítás |

#### 6. Session expired dialog

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| session_expired_dialog_title | Session expired | Munkamenet lejárt |
| session_expired_dialog_description | Please authenticate again! | Kérünk, jelentkezz be újból! |
| session_expired_dialog_action | OK | Rendben |

#### 7. Common error messages

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| error_message_network_error | Network error | Hálózati hiba |
| error_message_username_too_short | Username must at least 3 characters long! | A felhasználónévnek legalább 3 karaktert tartalmaznia kell! |
| error_message_username_too_long | Username can contain maximum 64 characters! | A felhasználónév maximum 64 karaktert tartalmazhat! |
| error_message_username_invalid_character | Username can only contain English and Hungarian ABC letters and numbers! | A felhasználónév csak a magyar ABC betűit és számokat tartalmazhat! |
| error_message_username_taken | The chosen username is already taken! | A választott felhasználónév már foglalt! |
| error_message_email_address_invalid | Invalid email address | Nem megfelelő email-cím! |
| error_message_email_taken | The chosen email address is already taken! | A választott email-cím már foglalt! |
| error_message_password_too_short | Password must be at least 12 characters long! | A jelszó legalább 12 karakter hosszú kell legyen! |
| error_message_password_too_long | Password can be maximum 64 characters long! | A jelszó maximum 64 karakter hosszú lehet! |
| error_message_password_invalid_character | Password contains invalid character! | A jelszó nem megengedett karaktert tartalmaz! |
| error_message_first_name_too_short | First name must be at least 3 characters long! | A keresztnévnek minimum 3 karakter hosszúnak kell lennie! |
| error_message_first_name_too_long | First name can be maximum 64 characters long! | A keresztnév maximum 64 karakter hosszú lehet! |
| error_message_first_name_contains_illegal_character | First name can contain only the letters of English and Hungarian ABC! | A keresztnév csak a magyar ABC betűit tartalmazhatja! |
| error_message_last_name_too_short | Last name must be at least 3 characters long! | A vezetéknévnek minimum 3 karakter hosszúnak kell lennie! |
| error_message_last_name_too_long | Last name can be maximum 64 characters long! | A vezetéknév maximum 64 karakter hosszú lehet! |
| error_message_last_name_contains_illegal_character | Last name can contain only the letters of English and Hungarian ABC and ' and -! | A keresztnév csak a magyar ABC betűit tartalmazhatja és a ' és - karaktereket! |
| error_message_date_of_birth_too_old_date | The oldest selectable date is 1900 January 1! | A legrégebbi választható dátum 1900. január 1.! |
| error_message_date_of_birth_too_recent_date | The newest selectable date is <current date - 8 years>! | A legrégebbi választható <jelenlegi dátum - 8 év>! |

\* the parts marked between <> characters must be replaced with appropriate dynamic values on the client

## Design

### Authentication token

The token that confirms the identity of the user and authorizes it to access protected operations is a JWT. The JWT contains the following user data:
- first name
- last name
- date of birth
- username
- email address

To access protected endpoints that requires the user to authenticate itself, the user must include its JWT as a Bearer Authentication Token. The JWT is signed with HMAC-SHA256 algorithm.

### Network communication

The login, registration and logout endpoints are simple HTTP endpoints. The user modification can be done using a GraphQL Mutation. The bearer token is sent back in the response body after successful login or registration.

#### HTTP endpoints

1. Login: `/user/login`
2. Register: `/user/register`
3. Logout: `/user/logout`

### Storing the password on the backend

Passwords should be stored as hashes. In this case BCrypt will be used to create the password hashes.

### Handling logout

After a user logs out, its token should be added to a blacklist. This blacklist must be persisted on the backend. To maintain this blacklist, a task must run on the backend daily, that removes expired blacklisted tokens.

### Input validation

Input validation must take place always on the backend, and should take place on the client. The reason why it should take place on the frontend too, is to reduce the load on the backend somewhat.

### Storing the JWT on client side

The JWT should be stored with the highest possible security on the client side.

### Error handling on backend

If any of the operation fails on the backend, it should send an appropriate response according to the type of API.

1. REST API: Proper error code should be sent, and the body should contain the identifier of the error from the localization table.
2. GraphQL: Error field should be used, and the message should contain the identifier of the error from the localization table.