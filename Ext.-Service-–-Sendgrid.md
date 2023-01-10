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

1. Sign up on Sendgrid & obtain your API key from <https://signup.sendgrid.com>
2. Open the **Email Validator Setup** tab, scroll down to **External Email Validation APIs** section and find the configuration card for **Sendgrid**
<img width="320" alt="Screenshot 2023-01-10 at 18 00 59" src="https://user-images.githubusercontent.com/104425540/211618108-18a09662-7459-43ed-be5c-5b224530c6e4.png">
<br><br>
3. Enter your API key then click "Save"
<br><br>
<img width="320" alt="Screenshot 2023-01-10 at 18 01 07" src="https://user-images.githubusercontent.com/104425540/211618136-0bd06ad1-e2ef-4daa-b744-0aca6439ce45.png">
<br><br><br>


4. From **Salesforce Setup**, search **Marketing App Extension** and click on **Email Validator** app:
* Find the **Sendgrid** service and activate it by editing the corresponding Action Type:
<img width="650" alt="Email Validator - Marketing App Extension" src="https://user-images.githubusercontent.com/104425540/209356421-c835de7a-a3a8-4e9a-a75f-e8601cc5ee46.jpeg">

<img width="400" alt="External Action Activation" src="https://user-images.githubusercontent.com/104425540/209356457-a0a54dcf-290e-4cf1-86b5-e5eb960f0900.jpeg">
<br><br><br><br>

5. From **Activity Type** related list, click on **New** and create a record with the following values:

Activity Name: **Email Approved (Sendgrid)** (this is just a label and you can name it as you want)

API Name: **Email_Approved_Sendgrid** (IMPORTANT: it MUST be spelled exactly like this)
<img width="650" alt="Activity Type - Sendgrid" src="https://user-images.githubusercontent.com/104425540/209356494-d1825c5a-550e-4f54-b4e6-e67441ff1640.png">
<br><br><br><br>

6. Assign the Marketing App Extension to all relevant Business Units:
<img width="650" alt="Email Validator - Business Unit Assignment" src="https://user-images.githubusercontent.com/117530343/208314297-84784a42-dbe9-41db-aff9-704f7715922d.png">
<br><br><br><br>

7. If not yet done, create a [Connected App for Pardot](https://github.com/SalesforceLabs/EmailValidator/wiki/1.-Setup-Guide#4-pardot-connected-app)