---
#### Keep in mind that this page describes features for iOS version.
#### Android version can have minor differences that [can be checked here](https://github.com/qualaroo/AndroidSDK/wiki).  
---
### Supported question types:
- Text
- Dropdown
- Radio
- Checkbox
- NPS

Each question has a title. Optionally you can add a description to question, and place it before or after the title.  
The title will always be displayed with bold font, description with regular.  

### Theme
Since version 1.5.0 usage of colors become more clear. There are 8 colors grouped into 4 sections:
- Primary
  - Background - used for background for every view
  - Text - used for questions (text and description), answers, and lead generation form input fields.
- UI Elements - used for accessory views like NPS, radio and checkbox buttons text views borders.
  - Normal - used for not selected or not active component (not selected answer, text view that isn't currently edited), also as a color of the button used to close the survey.
  - Selected - used for selected/active component (border of current text view, selected radio/checkbox button)
- Button Text - used for bottom "Next" button
  - Disabled
  - Enabled
- Button Background - used for bottom "Next" button
  - Disabled
  - Enabled

### Current features:
#### Autotracking vs survey showing on demand
There are two ways you can display a survey.
- Calling `showSurvey(with alias: String, on viewController: UIViewController)`
- Automatically when  UIViewController matching proper alias will show up.

First case: You call a function and if there is a survey with given alias (and it was fetched properly) new UIViewController will be presented on top of the given one. 
Second case: You don't do anything and survey will automatically show when on viewDidAppear method of a controller that name or title match any of active surveys. Under the hood, there is some class name extracting and matching, with some viewDidAppear swizzling.

You can disable the second mechanism while initializing Qualaroo framework, by adding autotracking param for configure method.
```
configure(withApiKey: "sampleApiKey", autotracking: false)
```

#### Languages
The Qualaroo SDK supports using languages for surveys.  
If the survey has questions written only for one language, then this language will be used.  

But, if there are more variations of the survey then we need to choose which one we should show to the current user.

To add more languages (or see those assigned to a specific survey), open the edit page of the survey from your Qualaroo dashboard. You should see this view on top of the screen.

![Where to check languages](https://user-images.githubusercontent.com/8074854/28914723-09d321cc-783d-11e7-80e7-0d48613e566b.png)  
You can expand languages list and check how many currently are supported.

So what happens when we have more than one language and we want to be sure that correct one will be displayed. There is a function:
```
Qualaroo.setPreferredSurveysLanguage("fr")
```
This function can throw an error if you try to send language code that is something different then valid ISO Language Code. For example, we support languages like "en", "fr", "hu", etc. But a language with a country code won't be supported. So "en-UK", "en-AU" or "fr-CA" won't be supported.

If a language that you have specified is not supported by the survey, we will try to use English. If English is not supported, then we will use the first one from supported languages list.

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