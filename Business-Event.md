Business events are used to track (and validate) real-money transactions.

&nbsp;

> :information_source:  
> Many games are hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.  

&nbsp;

>:warning:   
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation). 

## Getting receipts in Cocos2D
To get receipts from In-App purchases in Android and iOS please look this integration [guide](http://docs.sdkbox.com/en/plugins/iap/v3-cpp/) and especially look [here](http://docs.sdkbox.com/en/plugins/iap/v3-cpp/#implement-your-own-verification) as you need the IAP receipts to send with your business events.

## Android
#### Business event with receipt
When submitting a Business Event supply the following from the IAP procedure.
- **receipt** (INAPP_PURCHASE_DATA)
- **signature** (INAPP_DATA_SIGNATURE)

Read more about retrieving these needed fields at the Google documentation [here](http://developer.android.com/google/play/billing/billing_reference.html).

&nbsp;

Add a business event when an in-app purchase is completed (Google Play Store only supported at the moment).

- **C++**: `gameanalytics::cocos2d::GameAnalytics::addBusinessEvent("USD", 1000, "item", "id", "cart", "[receipt]", "[signature]");`
- **JS**: `ga.GameAnalytics.addBusinessEvent("USD", 1000, "item", "id", "cart", "[receipt]", "[signature]");`
- **Lua**: `ga.GameAnalytics:addBusinessEvent("USD", 1000, "item", "id", "cart", "[receipt]", "[signature]")`

&nbsp;

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase. <br>Max 10 unique values. | EndOfLevel
receipt          | string  | The transaction receipt. Null allowed. | null
signature        | base64 string  | The transaction receipt signature. Null allowed. | null

&nbsp;

If the receipt/signature is **null** (or is an invalid receipt) then it will be submitted to the GA server but will register as **not validated**. 

### Android receipt json schema

```
{
    "orderId": "<order_id>",
    "packageName": "<package_name>",
    "productId": "<product_id>",
    "purchaseTime": 1484080095335,
    "purchaseState": 0,
    "purchaseToken": "<purchase_token>"
}
```

The encoding of the receipt will be done by the GameAnalytics native Android library.

## iOS
#### Business event with receipt
When an in-app purchase is completed call the following method.

- **C++**: `gameanalytics::cocos2d::GameAnalytics::addBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", "[receipt]");`
- **JS**: `ga.GameAnalytics.addBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", "[receipt]");`
- **Lua**: `ga.GameAnalytics:addBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", "[receipt]")`

&nbsp;

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format.<br>  [http://openexchangerates.org/currencies.json](http://openexchangerates.org/currencies.json) | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase.<br>Max 10 unique values.| EndOfLevel
receipt          | base64 string  | The transaction receipt. Null allowed. | null

&nbsp;

If the receipt is **null** (or is an invalid receipt) then the GA servers will register that amount as **not validated**. 

&nbsp;

#### Business event with auto fetch receipt (iOS7+)
Using an alternative method it is possible to let the SDK **retrieve the receipt automatically** when called directly after a successful in-app purchase. The code performed by the SDK is identical (almost) to the objective-c example above for iOS7+.

> :warning:  
> Using this method on **iOS6.x** devices will cause the business event to be ignored. When supporting iOS6 you should retrieve and specify receipt manually.

- **C++**: `gameanalytics::cocos2d::GameAnalytics::addBusinessEventAndAutoFetchReceipt("USD", 999, "Weapon", "SwordOfFire", "Menu");`
- **JS**: `ga.GameAnalytics.addBusinessEventAndAutoFetchReceipt("USD", 999, "Weapon", "SwordOfFire", "Menu");`
- **Lua**: `ga.GameAnalytics:addBusinessEventAndAutoFetchReceipt("USD", 999, "Weapon", "SwordOfFire", "Menu")` 

## How to get receipts using SDKBOX IAP (Android and iOS)
It is assumed that you have already set up and configured SDKBOX IAP correctly, if not please go [here](http://docs.sdkbox.com/en/plugins/iap/) for more information on how to do this.

Make sure you have called these methods before making In-App purchases (where **iapListener** implements `public sdkbox::IAPListener`):
``` c++
sdkbox::IAP::enableUserSideVerification(true);
sdkbox::IAP::setListener(iapListener);
```

Here is how to get receipts and to use to send business events so they get marked as valid events:
``` c++
void MyIAPListenerClass::onSuccess(sdkbox::Product const& p)
{
#if CC_TARGET_PLATFORM == CC_PLATFORM_ANDROID
    gameanalytics::cocos2d::GameAnalytics::addBusinessEvent("USD", 1000, "item", "id", "cart", p.receipt.c_str(), p.receiptCipheredPayload.c_str());
#elif CC_TARGET_PLATFORM == CC_PLATFORM_IOS
    gameanalytics::cocos2d::GameAnalytics::addBusinessEvent("USD", 1000, "item", "id", "cart",  p.receiptCipheredPayload.c_str());
#endif
}
```

So on Android **receiptCipheredPayload** contains the signature needed for the business events and iOS **receiptCipheredPayload** is the receipt.

&nbsp;

> :information_source:  
> For more information regarding business events go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;

[**NEXT &nbsp;→**](Resource-Event)