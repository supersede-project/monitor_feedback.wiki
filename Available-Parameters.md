The following tables list the parameters that are available.

1. General configuration parameters on the application level
2. General configuration parameters for PUSH and PULL configurations (maybe merge in case of much overlap?)
3. Configuration parameters for a single feedback mechanism

For each parameter the following information is provided:

1. Name
2. Front-end component (same annotation also used in other fields):
   * * = Android as well as the Web client
   * _(A)_ = Android client specific
   * _(W)_ = Web client specific
3. Required: If a parameter is required or not (Y/N)
4. Values: Values allowed for the parameter
5. Default value: Default value if the parameter is not provided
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

# Application configuration
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|

# PUSH configuration
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| previewActive    | _(W)_ | ? | 0 or 1 | ? | Whether or not to present a preview of the feedback to the end-user |

# PULL configuration
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| likelihood            | _(A)_<br>? _(W)_ | N | Float [0,1]        | -1.0 _(A)_<br>? _(W)_ | Likelihood of a pull configuration to be chosen when a pull configuration is triggered randomly (triggerRandomPullFeedback)  |
| showIntermediateDialog            | _(A)_<br>? _(W)_ | N | 0 or 1        | 1 _(A)_<br>? _(W)_ | Show the user a pop up dialog if a pull feedback is triggered  |


## Mechanism configuration

# Attachment Mechanism (only for Web)
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| title            | * | Y | String        | - | Title of the attachment mechanism |

# Audio Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| maxTime            | * | N | Integer [1,n]   | 10 _(A)_<br>? _(W)_ | Maximal possible recording time  |
| title            | * | Y | String        | - | Title of the audio mechanism |

# Category Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| mandatory            | _(A)_<br>? _(W)_ | N | 0 or 1        | 0 | If it is mandatory to select at least one category |
| mandatoryReminder| _(A)_<br>? _(W)_ | Y | String        | - | Reminder shown to the user if no category is selected and it is mandatory |
| multiple            | * | N _(A)_<br>Y _(W)_ | 0 or 1        | 0 _(A)_<br>- _(W)_  | Single choice or multiple choice |
| options            | * | Y | Array of parameters | - | Choices |
| ownAllowed            | * | Y | 0 or 1        | - | Whether or not to display an 'other' option |
| title            | * | Y | String        | - | Title of the category mechanism |

# Rating Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| defaultRating            | * | Y | Integer [0,maxRating]        | - | Predefined rating |
| maxRating            | * | Y | Integer [1,n]        | - | Maximal possible rating |
| title            | * | Y | String        | - | Title of the rating mechanism |

# Screenshot Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| maxTextAnnotation | _(A)_<br>? _(W)_ | N _(A)_<br>? _(W)_ | Integer [0,n] | 0 | Maximal number of text annotations |
| title             | * | N | String        | - | Title of the screenshot mechanism |

# Text Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| fieldTextAlignment    | * | N | 'center', 'right', 'left'      | 'left' | Text alignment of the input text |
| fieldFontSize    | * | N | Integer [0,n]<br>Unit:<br>SP _(A)_<br>? _(W)_        | - | Font size of the input text |
| fieldFontType    | * | N | 'italic', 'bold', 'normal'      | 'normal' | Font type of the input text |
| hint             | * | N | String        | - | Hint of the text input field |
| label            | * | N | String        | - | Label of the text input field |
| labelPositioning | _(W)_ | N | 'left', 'right' | left | Position of the label |
| mandatory        | * | N | 0 or 1        | 0 | If it is mandatory to fill in some text |
| mandatoryReminder| * | N | String        | 'Default mandatory reminder text!' _(A)_<br>? _(W)_ | Reminder shown to the user if no text is filled in and it is mandatory |
| maxLength        | * | N | Integer [0,n] | - | Maximum number of characters allowed in the text input |
| maxLengthVisible | _(A)_ | N | 0 or 1 | 0 | If the maximum number of allowed characters is visible in the text input field |
| textareaFontColor| * | N | String<br>[#RRGGBB or #AARRGGBB] | black _(A)_<br> ? _(W)_ | Colour of the input text font |
| textLengthVisible | _(A)_ | N | 0 or 1 | 1 | If the current characters counter is visible in the text input field |
| title            | * | N | String        | - | Title of the text input field |



