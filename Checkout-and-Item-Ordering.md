## Requirements

### Goal of the function

With the "Checkout and Item Ordering" feature set, the user can place items into its basket, and then it can order items. The user can also view its previous orders.

### Screens

1. [Basket Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=229%3A1574&mode=design&t=Lw4g4ZcKW5f4Rwad-1)
    - The screen is available from top level navigation.
    - On this screen the user can see the current contents of its basket.
    - The basket can contain maximum 64 items.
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

## Design

TODO