# Email Validator for Pardot - Setup Guide

## Prerequisites
To use this package you would need to have access to a Salesforce org with at least 1 Pardot Business Unit already configured.
Email Validator for Pardot is a **Marketing App Extension** and makes use of the new External Action (Action Type) and External Activity (Activity Type) features of Pardot:
<img width="500" alt="Pardot - Marketing App Extensions" src="https://user-images.githubusercontent.com/117530343/208311120-933c829a-a945-41f3-b7cd-1de3afbefd00.png">

Learn more about Marketing App Extensions here: 
<https://help.salesforce.com/s/articleView?id=sf.pardot_extensions_overview.htm&type=5>

## Install Package
The package can be installed from the following URL: 
<https://login.salesforce.com/packaging/installPackage.apexp?p0=04t7S000000HOPi&isdtp=p1>

* Select “**Install for Admins Only**” and click on "**Install**"
<img width="937" alt="Package Installation - Select Install for Admins Only" src="https://user-images.githubusercontent.com/117530343/208311326-c22be86f-4bcc-4673-ba5b-5ae6d81df0b2.png">



## Assign the Permission Set
From Salesforce **Setup**, open the **Permission Set** menu item.
 
Find and assign the Permission Set “**Email Validator Admin**” to “**B2BMA Integration**” User and any other non-Admin user needing access to Email Validator Log records:

![Email Validator Admin permission set](https://user-images.githubusercontent.com/117530343/208311633-5f8e484b-3f08-4d20-ac20-34cb3ebf2fda.png)

<img width="852" alt="Email Validator Admin Permission Set - Assign to user" src="https://user-images.githubusercontent.com/117530343/208311701-48e188f0-e408-4584-b137-79f18ceed396.png">


## Configure your chosen service

### Abstract
* Intro (+links to website)
* Service description (taken from website)
* Obtain your API key (link)
* Updated date (when did you take the info from the external service)
  * Email Validation Rule
  * Configuration
  * Set API key in CMT
  * External Action
    * Activate packaged version
    * Create a new one using invocable action
  * Configure External Activity
  * Business Unit Assignment

### EmailRep

### Sendgrid

### ZeroBounce

