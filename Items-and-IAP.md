# Adding items
To add items, go to GameSparks' dashboard _Configurator_ => _Virtual Goods_

_Currency 1_ is what we use to store Tryllium information

_Short Code_: The string by which you want to identify this item\
_Name_: Any name for the item\
_Description_: Any description\
_Currency 1_: Enter how much Tryllium the item is supposed to cost\
_iOS Product ID_: This is only for in-app purchases with real money, otherwise leave blank\
_Max Quantity_: Player won't be able to own more than this quantity of this item\
_Tags_: Any extra info you want to tag onto the item\
_Type_: Leave as _Virtual Good_, unless it's a currency pack for IAP\
_Property Set_: This is for when you want to tag on extra info for the item, otherwise leave blank\
_Currency Costs_: This is for currency packs, otherwise leave blank\

# Buying items
See SimpleItemManager.cs.

Virtual Goods are returned as part of _AccountDetailsRequest_ as a JSON that looks like this:  
`{"oneHundredTryllium":2,"woodenSword":1}`

We use Json.Net to deserialize it. Please download and import into your project: https://assetstore.unity.com/packages/tools/input-management/json-net-for-unity-11347

Before using the script, please add to the virtual goods list to make sure that it includes all the virtual goods' short codes, so it can be properly deserialized.


# In App Purchasing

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
- `BuyConsumable()` - will trigger a buy request for `kProductIDConsumable`
- `BuyNonConsuamble()` - will trigger a buy request for `kProductIDNonConsumable`
- `BuySubscription()` - will trigger a buy request for `kProductIDSubscription`
- `validatePurchase(string receipt)` - called within `PurchaseProcessingResult ProcessPurchase(PurchaseEventArgs args)` after the purchase is made, for GameSparks to validate the receipt.
    - See the `response` callback for info returned after a validation. You can do any updating / refreshing here to show the player's new balance.
- `RestorePurchases()` - call this to restore purchases previously made by the customer.


If you want to run a test purchase in the example app, make sure the bundle identifier in Xcode is set to `com.zyetric.TestPurchase` and that the consumable's product ID is `com.zyetric.trypurchase.100tryllium`.

To make the test purchase, you can use the sandbox account that I have set up:\
Apple ID: mandy3188@gmail.com\
PW: CandyPapa123