### Programming Rules
#### Supported iOS versions: 
iOS 8 to iOS 11
#### Used Swift version: 
* Swift 4 (since 1.3.0)  
* Swift 3.1 (up to 1.2.2)
#### Other settings:
Bitcode is disabled.  
The framework includes `x86_64` and `i386` architectures.  
You can use a simulator, but you need to add custom stripping script to `Build Phases` in order to upload the archive to AppStore.  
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
If custom logo won't be set we will use application logo instead.