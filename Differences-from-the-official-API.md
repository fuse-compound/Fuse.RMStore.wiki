The official docs still are the bible for in app purchases so always [head here first](https://developer.apple.com/library/ios/documentation/NetworkingInternet/Conceptual/StoreKitGuide/Chapters/Products.html#//apple_ref/doc/uid/TP40008267-CH2-SW2)

However there are of course a few differences as [RMStore](https://github.com/robotmedia/RMStore) does a lot of work for us.

Below the titles will match a section of the official docs and will try to clarify some difference between them and our api.

# Retrieving Product Information

In the guide it says:

> you need the corresponding product object to create a payment request, so keep a reference to the array of product objects that’s returned to the delegate.

RMStore does this behind the scenes for us, so dont worry about this. You will be able to use `addPurchase` only providing the `productIdentifier` string. However because of this it is critical that you have successfully called `requestProducts` and are sure the product identifier was valid before using it in `addPurchase`.

### Price
We return the price as a localized string. The reason for this is that JS only has doubles and we don't want floating point inaccuracy in prices. We have chose an exact string instead of a inexact numeric.


# Detecting Irregular Activity

The guide says:

> If your users have an account with you, in addition to their App Store accounts, provide this additional piece of information when requesting payment.

The `addPurchase` & `restorePurchases` function can take an optional argument, which is then used as the `applicationUsername`. However like the guide says, this should be hashed in some secure way. This is outside the scope of the API.


# Finishing the Transaction

You do not have to do this yourself as it is handled by RMStore. It will finish after alerting you of success/failure.
