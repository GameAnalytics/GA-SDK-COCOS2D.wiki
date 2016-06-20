Business events are used to track (and validate) real-money transactions.
<br>
> :information_source:  
> Many games are hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.  

<br>
>:warning: <br>
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation). 

##Android
<br>
Business event with receipt
-------------------------
When submitting a Business Event supply the following from the IAP procedure.
- **receipt** (INAPP_PURCHASE_DATA)
- **signature** (INAPP_DATA_SIGNATURE)

Read more about retrieving these needed fields at the Google documentation [here](http://developer.android.com/google/play/billing/billing_reference.html).

<br>
Add a business event when an in-app purchase is completed.
``` c++
gameanalytics::GameAnalytics::addBusinessEventWithCurrency("USD", 1000, "item", "id", "cart", "[receipt]", "google_play", "[signature]");
```