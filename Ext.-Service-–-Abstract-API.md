# Abstract - Email Validation and Verification API

## Service Info
**Official Url:** 

https://www.abstractapi.com/api/email-verification-validation-api

**Service Description:**

Improve your delivery rate and clean your email lists with Abstract's industry-leading email verification API
* Real-time MX & SMTP check
* Typo checking and smart suggestion
* Disposable and free email providers check
* Privacy friendly (GDPR, CCPA)

**Obtain your API key here:**
https://app.abstractapi.com/users/signup?target=/api/email-validation/pricing/select

**Free tier:**
100 requests / month

## Email Validation Rule
We send the email address of the Pardot Prospect and we receive a numeric "**Quality Score**" [between 0 and 1]<br/>
If the Prospect's quality score is below 50% (0.5), we consider it as **potential spam**.

PRO TIP: You can adjust the default threshold of 0.5 from the **Email Validator Setup** tab, using the slider in the Abstract card:

![Screenshot 2023-01-09 at 19 37 22](https://user-images.githubusercontent.com/117530343/211382681-0ae31203-f98a-4c25-8a70-b4ca58351cbd.png)


## Email Validator Configuration
1. Sign up on Abstract & obtain your API key from <https://app.abstractapi.com/users/signup?target=/api/email-validation/pricing/select>
2. From **Salesforce Setup**, search **Custom Metadata Types** and locate "**Email Validator Setting**"
3. Click on "**Manage Records**"
<img width="650" alt="Email Validator - Custom Metadata Types" src="https://user-images.githubusercontent.com/117530343/208312882-82fd5001-ac28-4d16-983b-78780203dd56.png">
<br><br><br>

4. Edit the record named "**Abstract_API_Key**" and copy-paste your API key into the **Value** field
<img width="650" alt="APIKEY_Abstract" src="https://user-images.githubusercontent.com/117530343/208313078-09af58d5-960e-4e49-8418-ad01ead4ccee.png">
<br><br><br>

5. From **Salesforce Setup**, search **Marketing App Extension** and click on **Email Validator** app:
* Find the **Abstract** service and activate it by editing the corresponding Action Type:
<img width="650" alt="Email Validator - Marketing App Extension" src="https://user-images.githubusercontent.com/117530343/208313666-43d97374-3ded-4a25-a7ad-bd87b182e957.png">

<img width="400" alt="External Action Activation" src="https://user-images.githubusercontent.com/117530343/208313772-d828858d-a96f-46d3-ad04-9dac2946acd3.png">
<br><br><br><br>

6. From **Activity Type** related list, click on **New** and create a record with the following values:

Activity Name: **Email Approved (Abstract)** (this is just a label and you can name it as you want)

API Name: **Email_Approved_Abstract** (IMPORTANT: it MUST be spelled exactly like this)


<img width="650" alt="Activity Type - Abstract" src="https://user-images.githubusercontent.com/117530343/208314136-13118f5a-3fe6-415c-9c97-5d000464e025.png">
<br><br><br><br>

7. Assign the Marketing App Extension to all relevant Business Units:
<img width="650" alt="Email Validator - Business Unit Assignment" src="https://user-images.githubusercontent.com/117530343/208314297-84784a42-dbe9-41db-aff9-704f7715922d.png">
<br><br><br><br>

8. If not yet done, create a [Connected App for Pardot](https://github.com/SalesforceLabs/EmailValidator/wiki/1.-Setup-Guide#4-pardot-connected-app)