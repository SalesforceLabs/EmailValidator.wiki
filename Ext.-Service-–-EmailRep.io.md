# EmailRep.io

## Service Info
**Official Url:** 

https://emailrep.io/

**Service Description:**

[EmailRep](https://emailrep.io/) is a system of crawlers, scanners, and enrichment services that collect data on email addresses, domains, and internet personas.

EmailRep uses hundreds of data points from social media profiles, professional networking sites, dark web credential leaks, data breaches, phishing kits, phishing emails, spam lists, open mail relays, domain age and reputation, deliverability, and more to predict the risk of an email address.

**Obtain your API key here:**
https://emailrep.io/key

**Free tier:**
250 queries per month
up to 10 queries/day

## Email Validation Rule
If EmailRep flags an email address as "suspicious" we consider it as **potential spam**.

<img width="600" alt="EmailRepBusinessRule" src="https://user-images.githubusercontent.com/117530343/208857465-f6de5836-1e11-4fa4-b541-61fca8aa519d.png">


## Email Validator Configuration
1. Sign up on EmailRep & obtain your API key from <https://emailrep.io/key>
2. From **Salesforce Setup**, search **Custom Metadata Types** and locate "**Email Validator Setting**"
3. Click on "**Manage Records**"
<img width="650" alt="Email Validator - Custom Metadata Types" src="https://user-images.githubusercontent.com/117530343/208312882-82fd5001-ac28-4d16-983b-78780203dd56.png">
<br><br><br>

4. Edit the record named "**EmailRep_API_Key**" and copy-paste your API key into the **Value** field
TODO: Update image
<img width="650" alt="APIKEY_Abstract" src="https://user-images.githubusercontent.com/117530343/208313078-09af58d5-960e-4e49-8418-ad01ead4ccee.png">
<br><br><br>

5. From **Salesforce Setup**, search **Marketing App Extension** and click on **Email Validator** app:
* Find the **EmailRep** service and activate it by editing the corresponding Action Type:
<img width="650" alt="Email Validator - Marketing App Extension" src="https://user-images.githubusercontent.com/117530343/208313666-43d97374-3ded-4a25-a7ad-bd87b182e957.png">

<img width="400" alt="External Action Activation" src="https://user-images.githubusercontent.com/117530343/208313772-d828858d-a96f-46d3-ad04-9dac2946acd3.png">
<br><br><br><br>

6. From **Activity Type** related list, click on **New** and create a record with the following values:

Activity Name: **Email Approved (EmailRep.io)** (this is just a label and you can name it as you want)

API Name: **Email_Approved_EmailRep_io** (IMPORTANT: it MUST be spelled exactly like this)

TODO: Update image
<img width="650" alt="Activity Type - Abstract" src="https://user-images.githubusercontent.com/117530343/208314136-13118f5a-3fe6-415c-9c97-5d000464e025.png">
<br><br><br><br>

7. Assign the Marketing App Extension to all relevant Business Units:
<img width="650" alt="Email Validator - Business Unit Assignment" src="https://user-images.githubusercontent.com/117530343/208314297-84784a42-dbe9-41db-aff9-704f7715922d.png">
<br><br><br><br>

8. If not yet done, create a [Connected App for Pardot](https://github.com/SalesforceLabs/EmailValidator/wiki/1.-Setup-Guide#4-pardot-connected-app)