# Theme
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

# Logo
Each view has the logo displayed on top. For messages, it's in the middle of the view, for questions it's on the left side.  
The logo can be set on the dashboard and it can be different for every survey.  
If there is no logo specified for the survey, SDK is checking if there is default logo set. It can be done using:
```
Qualaroo.shared().setDefaultLogoImage(named: "Logo_Name")
```
If there is no such logo, then it tries to use default application icon from main application bundle.  
In rare cases when this is not possible, Qualaroo logo will be displayed.  

# Size
There are two options for a survey to show:
- Take only needed part of the screen - the survey will use only as much of screen as it needs. It will resize if the current question needs more or less of space. It will never cover status bar.  

|Portrait|Landscape|
|:---:|:---:|
|<img src="https://user-images.githubusercontent.com/8074854/35612957-c6586080-066a-11e8-8f5f-47ee6dfd1c32.png" width="225"/>|<img src="https://user-images.githubusercontent.com/8074854/35612977-d0b0183e-066a-11e8-9478-691f4db55903.png" width="400"/>|
- Show on fullscreen - the survey will take the whole screen. Questions will be displayed in the middle of a screen.  

|Portrait|Landscape|
|:---:|:---:|
|<img src="https://user-images.githubusercontent.com/8074854/35612980-d32a0084-066a-11e8-80a1-c9a84785a559.png" width="225"/>|<img src="https://user-images.githubusercontent.com/8074854/35612982-d5a83b0a-066a-11e8-8364-44fae1277cba.png" width="400"/>|

In both cases, if the question needs even more space then the whole screen can provide, answer part of the view will be scrollable.