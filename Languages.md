The Qualaroo SDK supports using different languages for surveys.  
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
