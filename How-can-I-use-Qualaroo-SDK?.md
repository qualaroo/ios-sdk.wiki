### Supported question types:
- Text
- Dropdown
- Radio
- Checkbox
- NPS

### Current features:
**Lead Generation Form** - You can add Lead Generation Form to gather user input. Each field can be set as required. The user won't be able to press "Next" button if any of the required fields are empty.

**Call-To-Action** - You can add call-to-action button for finishing messages. After pressing the button we can redirect a user to:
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