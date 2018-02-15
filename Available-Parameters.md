The following tables list the parameters that are available.

1. General configuration parameters on the application level
2. General configuration parameters PULL configurations
3. Configuration parameters for a single feedback mechanism

For each parameter the following information is provided:

1. Name
2. Cmp: Front-end component (same annotation also used in other fields):
   * * = Android as well as the Web client
   * _(A)_ = Android client specific
   * _(W)_ = Web client specific
3. Req. (Required): If a parameter is required or not (Y/N)
4. Values: Values allowed for the parameter
5. Default: Default value if the parameter is not provided
6. Description

Remark for the Android client:
* Regardless of the representation of integer numbers in the database on the orchestrator, in the resulting JSON configuration file which is retrieved from the orchestrator, all integer numbers 'i' must be in the format 'i.0'
as shown below (where maxLength = 200).  
    `"key": "maxLength",`  
    `"value": 200.0`
* Regardless of the representation of boolean values in the database on the orchestrator, in the resulting JSON configuration file which is retrieved from the orchestrator, all boolean values must be in the format '1.0' for 'true' or '0.0' for 'false' as shown below (where mandatory = true).  
    `"key": "mandatory",`  
    `"value": 1.0`
* Concerning the default values of some parameters, e.g., the default text size, they vary among the various devices running Android. So in cases where there are no unique default values covering all devices, no default value will be provided.

## General Configuration

### Application configuration
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| closeDialogOnSuccess | _(W)_ | N | 0 or 1 | 0 | Whether to close the dialog on successful feedback submission and show a separate success message |
| discardAsButton | _(W)_ | N | 0 or 1 | 0 | Whether to display the discard action as a button or link |
| feedbackFormTitle | _(W)_ | N | String | '' | Title displayed above the form inside the dialog |
| labelFontColor    | _(W)_ | N | hex value | - | General label font color |
| labelFontSize    | _(W)_ | N | integer | - | General label font size |
| labelFontWeight    | _(W)_ | N | 'bold', 'normal' or 100, 200, etc. | 'normal'  | General label font weight |
| mandatoryLabelStyle | _(W)_ | N | String | 'italic', 'bold', 'normal' | 'normal' | Label style for mandatory mechanisms |
| mandatorySign | _(W)_ | N | String e.g. '', '*' | '' | Sign to denote mandatory fields/inputs | 
| labelPositioning | _(W)_ | N | 'left', 'top' | 'left' | Position of the mechanism's label/title |
| reviewActive    | _(W)_ | N | 0 or 1 | 1 | Whether or not to present a preview of the feedback to the end-user |
| reviewFontFamily    | _(W)_ | N | String | - | Font family of the review text |
| reviewFontType    | _(W)_ | N | 'italic', 'bold', 'normal' | 'normal' | Font type of the review text |
| submissionPageMessage | _(W)_ | N | String | - | Message to show above the submission button to e.g. indicate who receives the feedback |

### PULL configuration
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| actionName | _(W)_ | N | 'click', 'change', etc. | - | Subparameter of userAction that describes the event on which the pull should get triggered |
| actionElement | _(W)_ | N | '#element', '.element', etc. | - | Subparameter of userAction that sets the element selector for the action |
| actionOnlyOncePerPageLoad | _(W)_ | N | 0 or 1 | 1 | Subparameter of userAction that sets whether the action is maximally triggered once after page load |
| doNotDisturbTimeDuration | _(W)_ | N |  |  | Seconds in which the user does not get shown a pull dialog again after one appeared. Stored in a cookie. |
| likelihood            | * | N | Float [0,1]        | -1.0 _(A)_<br>? _(W)_ | Likelihood of a pull configuration to be chosen when a pull configuration is triggered randomly (triggerRandomPullFeedback)  |
| onlyDisplayOnce | _(W)_ | N | 0 or 1 |  | Once the pull dialog is shown to the user, a cookie is set that prevents displaying the same dialog again. The cookie stores the pull configuration ID to decide whether the dialog belonging to the pull configuration was already shown. |
| pullDelay | _(W)_ | N |  |  | Seconds after page visits to wait with showing the dialog |
| showIntermediateDialog            | * | N | 0 or 1        | 1 _(A)_<br>? _(W)_ | Show the user a pop up dialog if a pull feedback is triggered  |
| userAction | _(W)_ | N |  |  | Allows to define actions after which the pull feedback mechanisms should get shown |


## Mechanism configuration

### Attachment Mechanism (only for Web)
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| title            | _(W)_ | Y | String        | - | Title of the attachment mechanism |
| maximumTotalFileSize            | _(W)_ | N | Number (Bytes)       | 0 (= no restriction) | Maximum total file size for the attachments (summed up) in bytes.  |

### Audio Mechanism
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| bitRate            | _(W)_ | N | Float [1,n]   | 10 | Audio bit rate |
| maxTime            | * | N | Integer [1,n]   | 10 | Maximal possible recording time  |
| title            | * | Y | String        | - | Title of the audio mechanism |

### Category Mechanism
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| mandatory            | * | N | 0 or 1        | 0 | If it is mandatory to select at least one category |
| mandatoryReminder| * | Y | String        | - | Reminder shown to the user if no category is selected and it is mandatory |
| multiple            | * | * | 0 or 1        | 0 | Single choice or multiple choice |
| options            | * | Y | Array of parameters | - | Choices |
| ownAllowed            | * | Y | 0 or 1        | - | Whether or not to display an 'other' option |
| title            | * | Y | String        | - | Title of the category mechanism |

### Rating Mechanism
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| defaultRating            | * | Y | Integer [0,maxRating]        | - | Predefined rating |
| maxRating            | * | Y | Integer [1,n]        | - | Maximal possible rating |
| title            | * | Y | String        | - | Title of the rating mechanism |

### Screenshot Mechanism
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| annotationExplanation | _(W)_ | N | String | - | Explanation for the annotations |
| arrowMouseover | _(W)_ | N | String | - | Mouseover for the arrow annotation |
| bitdepth | _(W)_ | N | Integer, e.g. 8 | - | Bit depth for screenshot |
| circleMouseover | _(W)_ | N | String | - | Mouseover for the circle annotation |
| filledRectMouseover | _(W)_ | N | String | - | Mouseover for the filled rectangle annotation |
| freehandMouseover | _(W)_ | N | String | - | Mouseover for the freehand drawing |
| manipulationOnObject | _(W)_ | N | 0 or 1 | 1 | Whether objects dragged on the screenshot can directly get modified on the screenshot itself with regard to color change and deletion |
| maxResolution | _(W)_ | N | String. Format <dim1>x<dim2>, e.g. 100x200 | 0 | Max resolution string |
| maxTextAnnotation | _(A)_ | N _(A)_ | Integer [0,n] | 0 | Maximal number of text annotations |
| title             | * | N | String        | - | Title of the screenshot mechanism |
| rectMouseover | _(W)_ | N | String | - | Mouseover for the rectangle annotation |
| sentimentSatisfiedMouseover | _(W)_ | N | String | - | Mouseover for the positive smiley annotation |
| sentimentDissatisfiedMouseover | _(W)_ | N | String | - | Mouseover for the negative smiley annotation |
| textMouseover | _(W)_ | N | String | - | Mouseover for the text annotation |
| thumbUpMouseover | _(W)_ | N | String | - | Mouseover for the thumb up annotation |
| thumbDownMouseover | _(W)_ | N | String | - | Mouseover for the thumb down annotation |

### Text Mechanism
| Name        | Cmp| Req. | Values | Default | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| borderColor | _(W)_ | N | hex value |  | Border color of the text input |
| borderWidth | _(W)_ | N | Integer [1,n] | | Border width of the text input |
| clearInput | _(W)_ | N | 0 or 1 | 0 | Whether to display a button to clear the input field |
| fieldBackgroundColor    | _(W)_ | N | hex value     | - | Background color of the text input field |
| fieldFontSize    | * | N | Integer [0,n]<br>Unit:<br>SP _(A)_<br>px _(W)_        | - | Font size of the input text |
| fieldFontType    | * | N | 'italic', 'bold', 'normal'      | 'normal' | Font type of the input text |
| fieldHeight | _(W)_ | N | Integer [1,n] | | Height of the text input field | 
| fieldTextAlignment    | * | N | 'center', 'right', 'left'      | 'left' | Text alignment of the input text |
| fieldWidth | _(W)_ | N | Integer [1,n] | | Width of the text input field |
| hint             | * | N | String        | - | Hint of the text input field |
| label            | * | N | String        | - | Label of the text input field |
| labelColor       | _(W)_ | N | String        | #000000 | Color of the label |
| labelFontSize       | _(W)_ | N | Integer [1,n]   | 15 | Font size of the label |
| labelPositioning | _(W)_ | N | 'left', 'right' | left | Position of the label |
| mandatory        | * | N | 0 or 1        | 0 | If it is mandatory to fill in some text |
| mandatoryReminder| * | N | String        | 'Default mandatory reminder text!' _(A)_<br>? _(W)_ | Reminder shown to the user if no text is filled in and it is mandatory |
| maxLength        | * | N | Integer [0,n] | - | Maximum number of characters allowed in the text input |
| maxLengthStrict | _(W)_ | N | 0 or 1 | 0 | Whether to prevent typing if max length is reached |
| maxLengthVisible | * | N | 0 or 1 | 0 | If the maximum number of allowed characters is visible in the text input field |
| textareaFontColor| * | N | String<br>[#RRGGBB or #AARRGGBB] | black _(A)_<br> black _(W)_ | Colour of the input text font |
| textLengthVisible | _(A)_ | N | 0 or 1 | 1 | If the current characters counter is visible in the text input field |
| title            | * | N | String        | - | Title of the text input field |




