The following tables list the parameters that are available.

1. General configuration parameters on the application level
2. General configuration parameters for PUSH and PULL configurations (maybe merge in case of much overlap?)
3. Configuration parameters for a single feedback mechanism

For each parameter the following information is provided:

1. Name
2. Front-end component:
   * * = Supported by the Android as well as the Web client
   * A = Only supported by the Android client
   * W = Only supported by the Web client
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

## General Configuration

# Application configuration
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|

# PUSH configuration
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| previewActive    | W | ? | 0 or 1 | ? | Whether or not to present a preview of the feedback to the end-user |

# PULL configuration
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|


## Mechanism configuration

# Attachment Mechanism (only for Web)
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|


# Audio Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|


# Category Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|


# Rating Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|


# Screenshot Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|


# Text Mechanism
| Name        | Front-end component| Required | Values | Default value | Description |
| :---------------- |:----------|:-----|:----------|:----------|:----------|
| maxLength        | * | N | Integer [0,n] | - | Maximal number of characters allowed in the text input |



