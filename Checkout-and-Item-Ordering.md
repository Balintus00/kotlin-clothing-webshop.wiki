## Requirements

### Goal of the function

With the "Checkout and Item Ordering" feature set, the user can place items into its basket, and then it can order items. The user can also view its previous orders.

### Screens

1. [Basket Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=229%3A1574&mode=design&t=Lw4g4ZcKW5f4Rwad-1)
    - The screen is available from top level navigation.
    - On this screen the user can see the current contents of its basket.
    - If the user clicks on any item, it is navigated to "Clothing Article Details Screen". On the details screen in this case the "Add to basket functionality is inactive".
    - The user can remove items from the basket on this screen.
    - The user can navigate to the "Order Finalization Screen" using the CTA button.

2. [Order Finalization Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=233%3A1894&mode=design&t=Lw4g4ZcKW5f4Rwad-1)
    - The screen is available from "Basket screen".
    - The user needs to fill the Country, City and Street text fields on this screen.
    - The user can finalize its order, and then navigate to "Purchase History Screen".
    - If the user navigates to the "Purchase History Screen", if it navigates back, it is navigated to the "Basket Screen".

3. [Purchase History Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=235%3A2330&mode=design&t=Lw4g4ZcKW5f4Rwad-1)
    - The screen is available from "Authenticated Profile Screen" and "Order Finalization Screen".
    - The user can see its previous orders listed on this screen.
    - The orders are loaded in an infinite scrolling list with pagination.

### Data attributes

```mermaid
erDiagram
    ORDER_ITEM {
        string ID PK
        string name "Must be at least 1 character, maximum 64 characters long. Can contain the letters of Hungarian ABC (it includes English ABC), numbers, whitespace and the following characters: comma,;,.,?,!, single and double quote,#,&,@,(,),-,+,%,=,/. ."
        string price "Minimum value is 500, maximum value is 5.000.000."
        string imageUrl
    }
    LOCATION {
        string country PK "Can contain Hungarian ABC letters (contains English ABC), and whitespace. Minimum length is 1, maximum length is 64. Whitespace cannot be first and last letter, exactly one can be between two other characters."
        string city PK "Can contain Hungarian ABC letters (contains English ABC), and whitespace. Minimum length is 1, maximum length is 128. Whitespace cannot be first and last letter, exactly one can be between two other characters."
        string street PK "Can contain Hungarian ABC letters (contains English ABC), whitespace and numbers, and the following special characters: /.-. Minimum length is 1, maximum length is 256. Whitespace cannot be first and last letter, exactly one can be between two other characters."
    }
    CUSTOMER {
        string ID PK
    }
    ORDER {
        string ID PK
        string placementDateTime "Contains the date and time, when the order was placed."
    }

    ORDER }o--|| CUSTOMER : owner
    ORDER }o--|| LOCATION : destination
    ORDER }|--|{ ORDER_ITEM : contents "1 Order can contain maximum 20 items."
```

### Localization

#### 1. Basket Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| basket_screen_top_app_bar_title | Basket | Kosár |
| basket_screen_finalize_order_button_text | Purchase | Vásárlás |
| basket_screen_item_action_remove_from_basket | Remove from basket | Eltávolítás a kosárból |
| basket_screen_empty_basket_text | Your basket is empty | Üres a kosarad |
| basket_screen_empty_cta_button_text | Browse clothing articles | Ruha árucikkek böngészése |
| basket_screen_loading_failure_error_message | Failed to load basket! | Sikertelen kosár betöltés! |
| basket_screen_item_removal_failure_error_message | Failed to remove item! | Sikertelen árucikk eltávolítás! |

#### 2. Order Finalization Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| order_finalization_screen_top_app_bar_title | Finalize order | Rendelés véglegesítése |
| order_finalization_screen_country_text_field_label | Country | Ország |
| order_finalization_screen_city_text_field_label | City | Város |
| order_finalization_screen_street_text_field_label | Street | Utca |
| order_finalization_finalize_order_button_text | Finish order | Rendelés véglegesítése |
| basket_screen_finalize_order_operation_failure_error_message | Failed to place order! | Sikertelen rendelés feladás! |

#### 3. Purchase History Screen

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| purchase_history_screen_top_app_bar_title | Purchase history | Vásárlási előzmények |
| purchase_history_screen_order_placement_date_time_format | <year>.<month>.<day> <hour>:<minute> | <year>.<month>.<day> <hour>:<minute> |
| purchase_history_screen_contained_item_count_of_order_label | <count> items | <count> árucikk |
| purchase_history_screen_history_loading_failure_error_message | Failed to load history! | Nem sikerült betölteni az előzményeket! |

#### 4. Checkout and Ordering Feature Set Common Parts

| Identifier | English value | Hungarian value |
| --- | --- | --- |
| huf_amount | <amount> HUF | <amount> Ft |
| total_amount_label | Total amount | Total amount |
| common_snackbar_action_name_retry | Retry | Újra |

\* the parts marked between <> characters must be replaced with appropriate dynamic values on the client

## Design

### Operations of the backend

The backend provides the following operations:

1. Place item into basket
    - Places the order item into the basket. If the basket is full, or the order item is invalid, the operation returns with error.

2. Get basket
    - Get the contents of the basket.

3. Remove item from basket
    - Removes order item from basket.

4. Place order
    - Client can send order items and location to place an order. The ordered items are removed from the basket.

5. Get order history
    - Client can retrieve paginated order history.
    - Resource are sent in descending order by placement date time.

### Order finalization process

When the client sends the order finalization request, it sends the IDs of order items, that was in the basket, when the basket's content was queried previously. The goal of this rule, is to provide a roughly well-functioning and simple solution to race conditions on the basket. This solution probably contains faults, so it should be improved further later.

### Network protocol

Every operation of the backend is available using GraphQL.

### Pagination page size

The backend must support different page sizes, it is the responsibility of the client to send the page size. For now, the client will use 20 as page size  for every operation in the feature set.

## Improvement ideas for the future

- Improve order finalization process race condition handling