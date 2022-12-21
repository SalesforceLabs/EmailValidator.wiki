# Sendgrid

## Service Info
**Official Url:** 

https://sendgrid.com/solutions/email-api/email-address-validation-api/

https://docs.sendgrid.com/ui/managing-contacts/email-address-validation

**Service Description:**

Use our real-time API to detect and suppress invalid email addresses. With a clean list, you reduce your bounce rate and perform better with mailbox providers to improve delivery.
* Real-time Email Address Validation API
* Machine Learning and mailbox provider-friendly tactics
* Ability to identify mistyped, inactive, non-existent, disposable, or shared (team@, help@)

**Obtain your API key here:**
https://signup.sendgrid.com/
Email Address Validation is available to Email API Pro and Premier level accounts only. Prior to upgrading your account to Pro or Premier, you will not see the option to create an Email Validation API key.

**Free tier:**
N/A

## Email Validation Rule
If Sendgrid's verdict attribute is different from "_Valid_" (i.e. _Risky_ or _Invalid_), we consider it as **potential spam**.

<img width="650" alt="SendgridVerdict" src="https://user-images.githubusercontent.com/117530343/208899528-def5f74d-b6b4-442c-9e81-ca3fcd2e2618.png">



## Email Validator Configuration
1. Sign up on Sendgrid & obtain your API key from <https://signup.sendgrid.com/>
2. From **Salesforce Setup**, search **Custom Metadata Types** and locate "**Email Validator Setting**"
3. Click on "**Manage Records**"
<img width="650" alt="Email Validator - Custom Metadata Types" src="https://user-images.githubusercontent.com/117530343/208312882-82fd5001-ac28-4d16-983b-78780203dd56.png">
<br><br><br>

4. Edit the record named "**Sendgrid_API_Key**" and copy-paste your API key into the **Value** field
TODO: Update image
<img width="650" alt="APIKEY_Abstract" src="https://user-images.githubusercontent.com/117530343/208313078-09af58d5-960e-4e49-8418-ad01ead4ccee.png">
<br><br><br>

5. From **Salesforce Setup**, search **Marketing App Extension** and click on **Email Validator** app:
* Find the **Sendgrid** service and activate it by editing the corresponding Action Type:
<img width="650" alt="Email Validator - Marketing App Extension" src="https://user-images.githubusercontent.com/117530343/208313666-43d97374-3ded-4a25-a7ad-bd87b182e957.png">

<img width="400" alt="External Action Activation" src="https://user-images.githubusercontent.com/117530343/208313772-d828858d-a96f-46d3-ad04-9dac2946acd3.png">
<br><br><br><br>

6. From **Activity Type** related list, click on **New** and create a record with the following values:

Activity Name: **Email Approved (Sendgrid)** (this is just a label and you can name it as you want)

API Name: **Email_Approved_Sendgrid** (IMPORTANT: it MUST be spelled exactly like this)

<br>TODO: Update image<br>
<img width="650" alt="Activity Type - Abstract" src="https://user-images.githubusercontent.com/117530343/208314136-13118f5a-3fe6-415c-9c97-5d000464e025.png">
<br><br><br><br>

7. Assign the Marketing App Extension to all relevant Business Units:
<img width="650" alt="Email Validator - Business Unit Assignment" src="https://user-images.githubusercontent.com/117530343/208314297-84784a42-dbe9-41db-aff9-704f7715922d.png">
<br><br><br><br>

8. If not yet done, create a [Connected App for Pardot](https://github.com/SalesforceLabs/EmailValidator/wiki/1.-Setup-Guide#4-pardot-connected-app)