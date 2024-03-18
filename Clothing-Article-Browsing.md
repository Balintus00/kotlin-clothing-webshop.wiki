## Requirements

### Goal of the function

The goal of the function is to provide the possibility to the user the explore the available clothing articles of the webshop.

### Screens

The clothing article browsing feature set contains the following screens:

1. [Featured Clothing Article Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=206%3A781&mode=design&t=8w5J4UQQBSybxu3u-1)
    - The screen is accessible from the top level navigation component.
    - On this screen the user can see its recommended clothing articles.
    - The recommendation pages are loaded into the infinite scrolling list.
    - If the article loading fails, the user is notified with a non-dismissive snackbar. The snackbar contains retry action.
    - From here the user can navigate to "Search Clothing Article Screen" using the trailing icon on the top app bar.
    - From here the user can navigate to "Clothing Article Details Screen" by choosing any clothing article.

2. [Search Clothing Article Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=208%3A1213&mode=design&t=8w5J4UQQBSybxu3u-1)
    - The screen is accessible from the "Featured Clothing Article Screen".
    - On this screen, the user can specify what kind of clothing articles it is searching.
    - The user can choose from the options below:
        - The user can specify the name or its part of the article it is looking for.
        - The user can specify the name or its part of the brand of the article it is looking for.
        - The user can specify the minimum and maximum amount of price of the search clothing articles.
        - The user can select what kind of categorical attributes (color, shade, graphical appearance, index name, garment group name) must have the searched clothing articles.
    - The user can navigate back to "Featured Clothing Article Screen" using the back button on the top app bar.
    - The user can navigate to the "Clothing Article Search Results Screen" after clicking the search button
        - The button is inactive by default, and becomes active after the user enters valid filter options.
        - If the user enters invalid filtering options, it must be shown on the screen on the input field or using snackbars, and the button becomes inactive.

3. [Clothing Article Search Results Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=208%3A980&mode=design&t=8w5J4UQQBSybxu3u-1)
    - The user can find on this screen the results of its previously initiated clothing article search operation.
    - If the query has many results, the result pages are loaded into the infinite scrolling list.
    - If the article loading fails, the user is notified with a non-dismissive snackbar. The snackbar contains retry action.
    - The user can navigate back from here to "Search Clothing Article Screen" by using the back button on the top app bar.
    - From here the user can navigate to "Clothing Article Details Screen" by choosing any clothing article.

4. [Clothing Article Details Screen](https://www.figma.com/file/kuVj7L3exr6zP33PS7Ki7n/Kotlin-Clothing-Webshop?type=design&node-id=209%3A2512&mode=design&t=8w5J4UQQBSybxu3u-1)
    - In this screen the user can see every detail of a clothing article.
    - Using the back button on the top app bar, the user can navigate back to the previous screen.
    - If the article loading fails, the user is notified with a non-dismissive snackbar. The snackbar contains retry action.
    - Using the FAB on the screen, it can add the clothing article to its shopping basket. After the clothing article is added to the basket, the user is navigated to the "Shopping Basket Screen". If the user navigates back from the "Shopping Basket Screen", it is navigated to the "Featured Clothing Article Screen".
    - If the "Add to basket operation fails" (that can be initiated with the FAB), the user is notified with a dismissive snackbar, and no navigation happens.

### Data attributes

```mermaid
erDiagram
    CLOTHING_ARTICLE {
        string name PK "Must be at least 1 character, maximum 64 characters long. Can contain the letters of Hungarian ABC (it includes English ABC), numbers, whitespace and the following characters: comma,;,.,?,!, single and double quote,#,&,@,(,),-,+,%,=,/.."
        int price "The price of the article in HUF. Minimum value is 500, maximum value is 5.000.000."
        string brand PK "Must be at least 1 character, maximum 64 characters long. Can contain the letters of Hungarian ABC (it includes English ABC), numbers and whitespace."
        string color "Categorical variable."
        string shade "Categorical variable."
        string graphicalAppearance "Categorical variable."
        string indexName "Categorical variable."
        string garmentGroupName "Categorical variable."
        string description "It can be maximum 4096 characters. Can contain the letters of Hungarian ABC (it includes English ABC), numbers, whitespace, and the following characters: new line, comma,;,.,?,!, single and double quote,#,&,@,(,),-,+,%,=,/. Can't start and end with newline, and two new line characters cannot be adjacent."
        string imageUrl "Contains the article's image's URL. Its origin and the beginning of its path always the same for every entity."
    }

    CLOTHING_ARTICLE_SEARCH_PARAMETER {
        string namePart "Can contain only such characters, that clothing article name can contain, and its maximum possible length is the same as the clothing article name attribute's maximum length."
        string brandPart "Can contain only such characters, that clothing article brand can contain, and its maximum possible length is the same as the clothing article brand attribute's maximum length."
        nullableInt minimumPrice "Its minimum and maximum value is the same as the price attribute of clothing article. If maximumPrice is specified, it must be lower or same."
        nullableInt minimumPrice "Its minimum and maximum value is the same as the price attribute of clothing article. If minimumPrice is specified, it must be higher or same."
        string[] colors "Must contain valid color values of the color attribute of clothing article."
        string[] shades "Must contain valid color values of the shade attribute of clothing article."
        string[] graphicalApperances "Must contain valid color values of the graphicalApperance attribute of clothing article."
        string[] indexNames "Must contain valid color values of the indexName attribute of clothing article."
        string[] garmentGroupNames "Must contain valid color values of the garmentGroupName attribute of clothing article."
    }
```

Possible values of **color** attribute:
1. Beige
2. Black
3. Blue
4. Bluish Green
5. Brown
6. Green
7. Grey
8. Khaki Green
9. Lilac Purple
10. Metal
11. Mole
12. Orange
13. Pink
14. Red
15. Turquoise
16. White
17. Yellow
18. Yellowish Green
19. Other

Possible values of **shade** attribute:
1. Bright
1. Dark
1. Dusty Light
1. Light
1. Medium
1. Medium Dusty
1. Other

Possible values of **graphicalAppearance** attribute:
1. All over pattern
1. Application/3D
1. Argyle
1. Chambray
1. Check
1. Colour blocking
1. Contrast
1. Denim
1. Dot
1. Embroidery
1. Front print
1. Glittering/Metallic
1. Hologram
1. Jacquard
1. Lace
1. Melange
1. Mesh
1. Metallic
1. Mixed solid/pattern
1. Neps
1. Other pattern
1. Other structure
1. Placement print
1. Sequin
1. Slub
1. Solid
1. Stripe
1. Transparent
1. Treatment

Possible values of **indexName** attribute:
1. Baby Sizes 50-98
1. Children Accessories
1. Swimwear
1. Children Sizes 134-170
1. Children Sizes 92-140
1. Divided
1. Ladies Accessories
1. Ladieswear
1. Lingeries/Tights
1. Menswear
1. Sport
1. Other

Possible values of **garmentGroupName** attribute:
1. Accessories
1. Blouses
1. Dressed
1. Dresses Ladies
1. Dresses/Skirts girls
1. Jersey Basic
1. Jersey Fancy
1. Knitwear
1. Outdoor
1. Shirts
1. Shoes
1. Shorts
1. Skirts
1. Socks and Tights
1. Special Offers
1. Swimwear
1. Trousers
1. Trousers Denim
1. Under
1. Nightwear
1. Woven/Jersey/Knitted mix Baby
1. Other

### Localization

TODO

## Design

### Operations of the backend

The backend provides the following operations:

1. Get recommended clothing articles
    - pagination is supported (last item's ID must be sent)
    - the results are sent in descending order of recommendation score.

2. Search articles
    - pagination is supported (last item's ID must be sent)
    - the results are sent in descending order of article creation date.

### Network protocol

Every operation of the backend is available using GraphQL.

### Pagination page size

The backend must support different page sizes, it is the responsibility of the client to send the page size. For now, the client will use 20 as page size  for every operation in the feature set.

### Infinite scroll behavior

When the user almost reaches the bottom of the list, and it is possible based on the last response (no response was sent, or the previous response contained a response with the requested page size), a request must be sent to the backend to retrieve the next page.

### Error handling on backend

If any of the operation fails on the backend, an appropriate response is sent, so the error field is used, and the message contains the identifier of the error from the localization table.

## Future ideas

- Support available sizes