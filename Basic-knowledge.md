There are three types of views that we can show:
- [Questions](#Questions)
- [Lead Generation Form](#LeadGen)
- [Messages](#Messages) 

<a name="Questions"></a>
# Questions
A question is a node that requires feedback from user.  
  
Each question has a title. Optionally you can add a description to question, and place it before or after the title.  
The title will always be displayed with bold font, description with regular. 

## Supported question types:
- [Text](#Text)
- [Dropdown](#Dropdown)
- [Radio](#Radio)
- [Checkbox](#Checkbox)
- [Net Promoter Score](#NPS)

<a name="Text"></a>
### Text
User can provide text answer for given question.  
If the question is required, one character is enough for an answer to be counted as valid.

<a name="Dropdown"></a>
### Dropdown
User have to select one answer from list. This view always is the same height.  
First one is selected by default.

<a name="Radio"></a>
### Radio
User have to select one answer from list. Longer the list - heigher the view.  
By default, none answer is selected.
If there is no next button displayed, selecting answer will go to next view without any possibility to change it again.  
If you want the user to have a possibility to change selected answer until he's sure, be sure to select  
- [x] `Always show confirmation button`  

option on question creation screen.

<a name="Checkbox"></a>
### Checkbox
User can select any number of answers from list. Longer the list - heigher the view.  
By default, none answer is selected.
If the question is required, one selected option is enough for an answer to be counted as valid.

<a name="NPS"></a>
### Net Promoter Score
User need to select score from 0 to 10. This is business standard.  
The question of this type is required.  
"Next" button is always visible.

<a name="LeadGen"></a>
# Lead Generation Form
Special type of question.  
Have a title and a description, just like a question.  
  
A user provides input for given form that can contain more than one text field.  
You can add Lead Generation Form to gather user input. Each field can be set as required. The user won't be able to press "Next" button if any of the required fields are empty.

<a name ="Messages"></a>
#  Messages