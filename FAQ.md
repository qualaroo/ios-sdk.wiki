### I created a survey, but it isn't showing.

**The most common mistake is to forget to activate the survey.** You can do it on dashboard main surveys list.
<img src="https://user-images.githubusercontent.com/8074854/38608520-e3a7f810-3d7b-11e8-9cf6-0e560a2e92b2.png" width="250" height="255">

Apart from that, there can be many different reasons why the survey is not showing.  

Check debug logs and compare to this list:  

**Qualaroo.SurveyError**
```
surveyIsInactive = 1
missingOrWrongId = 2
missingOrWrongName = 3
missingOrWrongAlias = 4
missingOrWrongSpec = 5
missingOrWrongLanguages = 6
missingOrWrongStartMap = 7
missingOrWrongQuestionList = 8
missingOrWrongMessageList = 9
missingOrWrongLeadGenFormList = 10
missingOrWrongRequireMap = 11
missingOrWrongOptionMap = 12
missingOrWrongThemeMap = 13
notSupportedThemeConfiguration = 14
```
**Qualaroo.MessageError**
```
missingOrWrongId = 1
missingOrWrongDescription = 2
```
**Qualaroo.QuestionError**
```
missingOrWrongId = 1
missingQuestionType = 2
unknownQuestionType = 3
missingOrWrongTitle = 4
missingOrWrongAnswerList = 5
missingOrWrongRandomFlag = 6
npsTypeCorruption = 7
wrongAnswerNumber = 8
```
**Qualaroo.LeadGenFormError**
```
missingOrWrongId = 1
wrongOrMissingQuestionIdList = 2
noQuestionMatchId = 3
wrongQuestionCount = 4
```
**Qualaroo.AnswerError**
```
missingOrWrongId = 1
missingOrWrongTitle = 2
```
**Qualaroo.FetchSurveyError**
```
noDataFetched = 1
emptyOrMalformedDataFetched = 2
```
**Qualaroo.UserError**
```
wrongLanguageCode = 1
```

All `FetchSurveyError` and `missingOrWrong` errors are in most cases backend issues.  
`notSupportedThemeConfiguration` and `unknownQuestionType` probably means that you need to update your SDK and/or web application version in order to support this type. Or you've already updated it, and current surveys need to be updated also (simply by opening them on the dashboard and saving again).