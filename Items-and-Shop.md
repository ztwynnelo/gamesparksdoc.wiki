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
"requiredLevel": 2,
"price": 0}
```
Press `Insert` to insert the item into the database. Repeat and insert as many items as needed. These item descriptions can only be modified through this method and will not have any public API methods available. If any of these fields need to be modified, please inform Wynne on Slack - it's not complicated to modify them, just need to know exactly what needs to be changed.

## Accessing the items / shop with API

`ItemManager.cs` contains methods to retrieve player inventory, list shop items and buy items.

- `GetPlayerDetails()` - get the current player's details
    - Response
        - `level`: the level of the current player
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
        - See `PopulateShop()` to see how the shop is populated from the received data.
        - `name` (string): `shopItemsWrapper.shopItems [i].item.name`
        - `description` (string): `shopItemsWrapper.shopItems [i].item.description`
        - `requiredLevel` (int): `shopItemsWrapper.shopItems [i].item.requiredLevel.`
        - `price` (int): `shopItemsWrapper.shopItems [i].item.price`
        - `priceLocked` (bool) (when user doesn't have enough balance for the item): `shopItemsWrapper.shopItems [i].priceLocked`
        - `alreadyOwned` (bool): `shopItemsWrapper.shopItems [i].alreadyOwned`
- `BuyItem(string shortCode)` - Given an item shortcode, checks if the current user has enough Tryllium to purchase the item, and if so, carries out the purchases, otherwise returns an error
    - note: as of now, the player can purchase the item even if they do not have the required level

## In App Purchasing

Firstly, enable In App Purchasing following the guide here: https://docs.unity3d.com/Manual/UnityIAPSettingUp.html

Next, add your in-app products to iTunes Connect with these instructions: https://docs.unity3d.com/Manual/UnityIAPAppleConfiguration.html

Set up sandbox testers following the above guide as well.

Then go into GameSparks and add the in-app products to the GS systems like this: https://docs.gamesparks.com/tutorials/currencies--virtual-goods-and-achievements/managing-in-app-purchases.html#setting-up-a-virtual-good-for-purchasing-with-a-virtual-currency
In `Type`, make sure to choose `Currency Pack` (for our purposes). When a currency pack is purchased, the amount automatically gets added to the user's balance.

After all the above are set up, use the following script to access functions to make in app purchases:
`Purchaser.cs` - Majority of the script is borrowed from Unity's official IAP guide: https://unity3d.com/learn/tutorials/topics/ads-analytics/integrating-unity-iap-your-game

Here is a quick summary of the flow of what is happening during an in-app purchase:
> The player requests a purchase to be made within the Game Client.  
> The Game Client calls the Store API on the device to process the transaction.  
> The Store API responds with a receipt.  
> The Game Client sends the receipt through to the GameSparks platform.  
> The GameSparks platform validates the receipt and adds the purchased Virtual Goods to the player's profile.  

Here are explanations of usage of the script:
- `kProductIDConsumable` / `kProductIDNonConsumable` / `kProductIDSubscription` - replace with the product ID that you set up in iTunes Connect.
- `kProductNameAppleSubscription` - replace with your app's bundle ID.
- `GetVirtualGoodsRequest()` - returns a list of virtual goods that the current player has purchased. Mainly used for testing / validation purposes.
    - `virtualGoods`: the virtual goods that the current player has purchased
- `validatePurchase(string receipt)` - called within `PurchaseProcessingResult ProcessPurchase(PurchaseEventArgs args)` after the purchase is made, for GameSparks to validate the receipt.
    - See the `response` callback for info returned after a validation. You can do any updating / refreshing here to show the player's new balance.