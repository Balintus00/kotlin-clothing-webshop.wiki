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

### 1. Unauthenticated Profile Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| unauthenticated_profile_screen_title | Register or sign in to access more features! | Regisztrálj vagy jelentkezz be, hogy hozzáférj minden funkcióhoz! |
| unauthenticated_profile_screen_description | After signing in, you can buy articles, and see your order history. | Bejelentkezés után vásárolhatsz ruhacikkeket, és megnézheted a vásárlási előzményeid.
| unauthenticated_profile_screen_login_button_text | Login | Bejelentkezés |
| unauthenticated_profile_screen_registration_button_text | Register | Regisztráció |


### 2. Login Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| login_screen_top_app_bar_title | Login | Bejelentkezés |
| login_screen_email_text_field_label | Email | Email |
| login_screen_password_text_field_label | Password | Jelszó |
| login_screen_login_button_text | Login | Bejelentkezés |

### 3. Registration Screen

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

### 4. Authenticated Profile Screen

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


### 5. Modify Account Screen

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