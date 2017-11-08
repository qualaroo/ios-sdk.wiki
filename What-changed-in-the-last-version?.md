Change Log:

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