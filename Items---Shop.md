## Adding item info to the database
Firstly, you want to add items to the items database. This can be done by logging into GameSparks, make sure you're on Arena Heroes.

Then click on "Data Explorer" on the left hand side bar. Under "Collections", click on "Metadata", then click on "meta.items".

Click on "Insert" and enter items with the following format into the text box. The `type` attribute should always be `Item` as below.
```
{"type": "Item",
"shortCode": "woodenSword",
"name": "Wooden Sword",
"description": "A simple wooden sword.",
"character": "healer",
"itemType": "weapon",
"requiredExp": 1000,
"price": 0}
```
Press `Insert` to insert the item into the database. Repeat and insert as many items as needed. These item descriptions can only be modified through this method and will not have any public API methods available. If any of these fields need to be modified, please inform Wynne on Slack - it's not complicated to modify them, just need to know exactly what needs to be changed.

## Accessing the items / shop with API

`ItemManager.cs` contains methods to retrieve player inventory, list shop items and buy items.

- `GetPlayerDetails()` - get the current player's details
    - Response
        - `exp`: the amount of exp the player has accumulated
        - `currency1`: the amount of Tryllium the player possesses
- `GrantExperience(int expAmount)` - grants the current player a set amount of experience, mainly for testing purposes
    - `expAmount`: the amount of exp to grant
- `GrantTryllium(int amount)` - grants the current player a set amount of Tryllium, mainly for testing purposes
    - `amount`: the amount of Tryllium to grant
- `GetItems(string itemType, string character)` - show the shop items available
    - `itemType`: enter a name of itemType to only show items that fit the itemType, or enter an empty string to show all items.
    - `character`: same as above, except for items that are applicable to the specified character
    - Response
        - Items are returned as a `ShopItemsWrapper` object
        - See `PopulateShop()` to see how the shop is populated from the received data. All the item data, including name, price, description, whether the player owns the item already etc. are accessible there.
- `BuyItem(string shortCode)` - Given an item shortcode, checks if the current user has enough Tryllium to purchase the item, and if so, carries out the purchases, otherwise returns an error
    - note: as of now, the player can purchase the item even if they do not have the required level