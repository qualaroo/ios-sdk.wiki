There are two ways you can display a survey.
- Calling `showSurvey(with alias: String, on viewController: UIViewController)`
- Automatically when  UIViewController matching proper alias will show up.

First case: You call a function and if there is a survey with given alias (and it was fetched properly) new UIViewController will be presented on top of the given one. 
Second case: You don't do anything and survey will automatically show when on viewDidAppear method of a controller that name or title match any of active surveys. Under the hood, there is some class name extracting and matching, with some viewDidAppear swizzling.

You can disable the second mechanism while initializing Qualaroo framework, by adding autotracking param for configure method.
```
configure(withApiKey: "sampleApiKey", autotracking: false)
```
