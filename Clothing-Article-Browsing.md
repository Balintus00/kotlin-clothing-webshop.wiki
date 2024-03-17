## Requirements

### Goal of the function

### Screens

The clothing article browsing feature set contains the following screens:

1. Featured Clothing Article Screen

2. Search Clothing Article Screen

3. Clothing Article Search Results Screen

4. Clothing Article Details Screen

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
        string productGroupName "Categorical variable."
        string description "It can be maximum 4096 characters. Can contain the letters of Hungarian ABC (it includes English ABC), numbers, whitespace, and the following characters: new line, comma,;,.,?,!, single and double quote,#,&,@,(,),-,+,%,=,/. Can't start and end with newline, and two new line characters cannot be adjacent."
        string imageUrl "Contains the article's image's URL. Its origin and the beginning of its path always the same for every entity."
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
16. Unknown
17. White
18. Yellow
19. Yellowish Green
20. Undefined

Possible values of **shade** attribute:
1. Bright
1. Dark
1. Dusty Light
1. Light
1. Medium
1. Medium Dusty
1. Unknown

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
1.  Unknown

Possible values of **indexName** attribute:
1.

Possible values of **garmentGroupName** attribute:
1.

Possible values of **productGroupName** attribute:
1.

## Design

TODO