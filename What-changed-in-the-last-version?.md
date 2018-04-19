Change Log:

<details open>
  <summary>1.7.1</summary><p>

* Swift version 4.1
</p></details>

<details open>
  <summary>1.7.0</summary><p>

* **[Breaking change]** Use configure with `configure(with apiKey: String)` instead of `configure(withApiKey apiKey: String, autotracking: Bool = true)`.
* Autotracking is now disabled by default - previously it was enabled. Use `turnOnAutoShow()` and `turnOffAutoShow()` to control this feature.
* Bitcode has been enabled.
* Personalized questions can be now used.
* Binary question types support.
* You can now get answer callbacks by adding delegate object to `showSurvey` call.
* You can now force SDK to update surveys list before scheduled time by calling `updateSurveysNow()`.
* Minor UI/UX changes.
* Possibility to set a custom default icon for all displayed surveys.
</p></details>

<details open>
  <summary>1.6.4</summary><p>

* Possibility to change default logo image.
</p></details>

<details open>
  <summary>1.6.3</summary><p>

* Removed force unwrap on the application icon.
</p></details>

<details open>
  <summary>1.6.2</summary><p>

* Fixed NPS crash
</p></details>

<details open>
  <summary>1.6.1</summary><p>

* Fixed setting Custom Properties
</p></details>

<details open>
  <summary>1.6.0</summary><p>

* Possibility to get basic survey events
    - surveyDidStart
    - surveyDidFinish
    - surveyDidDismiss
    - surveyDidCloseWithErrorMessage
* Responses from one survey will now be gathered as single response and grouped on Report page.
</p></details>

<details open>
  <summary>1.5.0</summary><p>

* Support for displaying question's description.
* Support for more color's customization options.
* Possibility to anchor more than just one answer at the bottom.
* Freeform comments added to radio and checkbox questions.
* Added possibility to force show survey regardless of any targeting options.
* Minor UI tweaks for the LeadGenForm view.
</p></details>

<details open>
  <summary>1.4.4</summary><p>

* Removing 72 hours pause between showing the same survey again.
* Ignoring the whole survey if it contains unsupported node type.
* Fixed showing survey when UIViewController is not passed and rootViewController isn't UINavigation controller.
* Swift version 4.0.3.
</p></details>

<details open>
  <summary>1.4.3</summary><p>

* Adding **@objc** annotation to all public methods.
</p></details>

<details open>
  <summary>1.4.2</summary><p>

* Using `numericAndPuntctation` keyboard for Lead Generation Form phone field.
* Delay view change after selecting answer when on single answer questions view by 100ms.
</p></details>


<details open>
  <summary>1.4.1</summary><p>

* **[Breaking change]** Using `rootViewController` for displaying surveys, when nil is passed second parameter in `Qualaroo.shared.showSurvey(with: String, on: UIViewController)`.
* Fix for iPhone X to pin surveys to the very bottom of the screen.
</p></details>


<details open>
  <summary>1.4.0</summary><p>

* Added support for Lead Generation Form
* Added few targeting options: 
  * By known/unknown users.
  * By device type.
  * Only selected percentage of users.
* Added possibility to display call-to-action button on messages.
* **[Breaking change]** Try-catch mechanism replaced with logging results of actions.
* Possibility to add/remove a single user property to an existing dictionary and to get current user properties (the dictionary is in memory only).
* Added static functions that can be used to check if the configuration with apiKey was done: `isConfigured()` and to check if survey list was already downloaded: `isReady()`.
* Logo image can be set and then downloaded from the dashboard.
</p></details>
<details open>
  <summary>1.3.0</summary><p>

  * Using Swift 4.
  * Added support for dropdown question type.
  * Survey will take as much place as it needs to display question now. (It will resize itself to top if needed.)
  * Changed margins and spacing for all views.
  * All animations now takes the same amount of time - 300 milliseconds.
</p></details>
<details open>
  <summary>1.2.2</summary><p>

  * Adjusted margins for single answer selection list (radio) and multiple answer selection list (checkbox).
  * Fixed incorrect size of question header.
</p></details>
<details open>
  <summary>1.2.1</summary><p>

  * Bitcode disabled. 
</p></details>
<details open>
  <summary>1.2.0</summary><p>

  * Added support for iOS 11. 
  * Added support for iOS 8.
  * Possibility to target by device type (iPad, iPhone).
  * Possibility to target by known/unknown user.
  * Possibility to target only chosen percent of users.
</p></details>
<details open>
  <summary>1.1.0</summary><p>

  * Option to hide "Next" button for questions with single answer (radio questions).
  * Removing Qualaroo branding from final message screen.
  * Theme is now fetched from backend and cannot be set in in code.
  * Mandatory mode, where a user cannot dismiss survey before the last view.
  * Fullscreen mode, that covers the whole screen.
  * Possibility to add/remove/update custom properties.
  * Added Drag&Scroll pattern for questions with long answer list.
</p></details>
<details open>
  <summary>1.0.0</summary><p>

  * Recording impressions.
  * Slideing added to NPS questions.
  * Minor graphic adjustments.
</p></details>
<details open>
  <summary>0.8.0</summary><p>

  * First release of native Qualaroo SDK :)
</p></details>