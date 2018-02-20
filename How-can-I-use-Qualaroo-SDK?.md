---
#### Keep in mind that this page describes features for iOS version.
#### Android version can have minor differences that [can be checked here](https://github.com/qualaroo/AndroidSDK/wiki).  
---
### [[Basic knowledge]]  
>If you want to know what types of view we are supporting
---
### [[Customisation options]]
>If you want to know how to change colors, logo, and size of the view.
---
### [[Showing survey]]
>If you want to know ways to display a survey.
---
### Current features:
#### [[Languages]]

#### Lead Generation Form
You can add Lead Generation Form to gather user input. Each field can be set as required. The user won't be able to press "Next" button if any of the required fields are empty.

#### Call-To-Action
You can add call-to-action button for finishing messages. After pressing the button we can redirect a user to:
- Safari - We can use any link here. Scheme: `https://<link-here>`
- Mail - We can open pre-created mail with a prefilled receiver. Optionally we can add "cc", "subject", and "body" Scheme: `mailto:email@adress.com?cc=some@adress.com&subject=About%20the%20Survey!&body=Hello%20Qualaroo!`
- Phone - We can use any phone number. Scheme: `tel:1-222-333-4444` or `telprompt: 1-222-333-4444` if we want to ask the user first, before calling.
- FaceTime - Scheme: `facetime://user@example.com` or `facetime-audio://user@example.com`
- SMS - Scheme: `sms:1-222-333-444`
- Map - Supports setting any map type (standard, satellite, hybrid, transit), prefilled search, address, location, zoom level, etc. Scheme: `http://maps.apple.com/<custom-query>`. More info about supported queries can be checked [here](https://developer.apple.com/library/content/featuredarticles/iPhoneURLScheme_Reference/MapLinks/MapLinks.html#//apple_ref/doc/uid/TP40007899-CH5-SW1).
- AppStore
- YouTube video
- iTunes
- Application Settings
- Any application installed by the user that support some deeplink scheme.

### Current targeting options:
**Custom properties** - Sometimes you might want to add a targeting conditions that are specific to your product and application users.   
For instance, you might decide to display a survey only to users who made a purchase in the past 30 days and only when the shopping cart contains exactly 2 items or client type is a trial.

First, you need to name these properties and create a valid rule using proper dashboard field.

A rule can be created like `(last_purchase_time<30 and shopping_cart_count=2) or client_type="trial"`.  
Then, when the rule is created and accepted, we can go back to app and set user properties for current user:
```
Qualaroo.shared.setUserProperties(["last_purchase_time": "\(user.lastPurchaseTime)",
                                   "shopping_cart_count": "\(user.cart.items.count)",
                                   "client_type": user.type])
```
If a user fulfills a given rule - the survey will show. It won't show for any user that is not fulfilling rule or if you didn't provide at least one of needed properties.

**Identity** - You can decide whether you want to show survey to `know` user, `unknown`, or to `both`. You can set userID by calling `Qualaroo.shared.setUserID("UserID as String")`
* Known users - This option will display survey only to these users for which you set their `userID`.
* Unknown users - This option will display survey only to these users for which you haven't set their `userID`.
* Both - This option will display survey regardless of `userID`.

**Device type** - You can decide whether you want this survey to be shown to users of iPads, iPhones or both.  

**Percentage** - You can decide how many percents of users will be able to see this survey. Once decided that user is not in this group we won't check this survey for him again unless you raise in targeting options percent of visitors that are targeted.

### Current activation options:
**Manually**  
**By date**  
**By number of responses**