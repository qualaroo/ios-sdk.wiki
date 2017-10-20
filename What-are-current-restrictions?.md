### Programming Rules
#### Supported iOS versions: 
iOS 8 to iOS 11
#### Used Swift version: 
Swift 4 (since 1.3.0)  
Swift 3.1 (up to 1.2.2)
#### Other settings:
- Bitcode is disabled.  
- The framework includes `x86_64` and `i386` architectures.  
- You can use a simulator, but you need to add custom stripping script to `Build Phases` in order to upload the archive to AppStore.  
More about why do we need to do this is described [here](http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/) and [here](https://dahuayuan.wordpress.com/2017/10/18/how-to-upload-an-app-with-universal-framework/).

### Business Rules
#### Supported options of displaying survey
**Fullscreen** - You can configure survey to take the whole screen or only part of it.  
* If the fullscreen mode was selected, a question will be centered and rest of view will have the same color as you have set for background.  
* If the fullscreen mode wasn't selected, a question will be displayed at the bottom of screen and rest of screen will be blurred using selected blur type (`dark`, `light`, `very light`). A survey will resize for each question and take as much space as it needs, but it will leave status bar uncovered.  

**Mandatory** - You can configure survey to be mandatory or optional.
* If the mandatory option wasn't selected, a user will be able to dismiss survey at any question by pressing close (`x`)button or tapping on dimmed view if a survey isn't fullscreen. We are sending responses after each answer, so previously answered question won't be lost.
* If the mandatory option was selected, a user will need to finish survey before it can be dismissed. Close button will be removed and tapping dimmed background won't have any effect.  

#### Customization options
We support setting colors for background, text, buttons (enabled, disabled colors and color of text on the button). Apart from that, there is a possibility to set border color which is used for: the color of the accessories on lists (radio and checkbox images), NPS control, text field border, close button.
If custom logo won't be set we will use your iOS app icon instead.

#### Supported options for targeting survey
**Frequency** - You can decide how often a user would be able to see this survey. Three options are possible. Regardless which one will be chosen minimum amount of time before showing the same survey again is 72 hours.
* `Only show once per user` - means user won't see this survey again if he saw it at least once. He doesn't even need to answer any question displaying this survey once stops it from displaying it again.
* `Continue showing until a user provides a response` - this option says that survey will be displayed every time until the user finishes the survey. Very important - we count survey as finished, the moment it will be closed. Doesn't necessarily means that he saw all the questions. If user closed survey, a question doesn't lead to the next one or internal error of any type occurred - the survey will be count as finished and won't show up again. A survey won't be finished if the user closed application while the survey was opened - even if he answered all the questions.
* `Continue showing even if a user has responded` - this option will make us show survey as often as it will be triggered, but still maintaining 72 hours rule.

**Custom Properties** - Way to provide more complex filtering mechanism. The survey will be shown only to these users which properties match provided rule. Keep in mind that survey still has to be triggered somehow, changing user properties do not activate the survey.
