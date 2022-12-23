# ZeroBounce - Email Validation API

## Service Info
**Official Url:** 
https://www.zerobounce.net/email-validation-api.html

**Service Description:**
> Bounces, spam complaints, spam traps and bots – they all wreak havoc on your email marketing. Let our email validator remove them from your list, so you can reconnect with your subscribers and boost your click rates.
> The ZeroBounce email validation API operates both in real time and in bulk. 
> If you need to verify emails consistently and would like to save time and automate the process, we recommend using the bulk feature.

**EMAIL VALIDATOR NOTE: Due to the nature of the Pardot External Action we just implemented the real-time API**

> The API detects more than 30 types of risky email addresses, prevents them from getting on your list and helps to maintain your email hygiene for a longer period of time. A healthy email list supports your sender reputation and is a cornerstone of good email deliverability.

> Activate the API today by installing it on your registration and signup forms, or wherever you collect email addresses online.

> Need help getting started with the email validation API? Get in touch with our customer support team. 
> We are here to answer your questions and assist you around the clock, 365 days a year.

**Obtain your API key here:**
https://www.zerobounce.net/members/register/

**Free tier:**
100 emails / month (+sandbox to test it)

## Email Validation Rule
If ZeroBounce **status** attribute is different from "_valid_" (i.e. it's one of _invalid_, _catch-all_, _unknown_, _spamtrap_, _abuse_, _do_not_mail_), we consider it as **potential spam**.

<img width="800" alt="ZeroBounceValidationRule" src="https://user-images.githubusercontent.com/117530343/208902179-5580f58b-e7fa-429f-a493-fd017347bec5.png">




## Email Validator Configuration
1. Sign up on ZeroBounce & obtain your API key from <https://www.zerobounce.net/members/register/>
2. From **Salesforce Setup**, search **Custom Metadata Types** and locate "**Email Validator Setting**"
3. Click on "**Manage Records**"
<img width="650" alt="Email Validator - Custom Metadata Types" src="https://user-images.githubusercontent.com/117530343/208312882-82fd5001-ac28-4d16-983b-78780203dd56.png">
<br><br><br>

4. Edit the record named "**Zerobounce_API_Key**" and copy-paste your API key into the **Value** field
<img width="650" alt="APIKEY_Zerobounce" src="https://user-images.githubusercontent.com/104425540/209355343-a3e30992-45ec-4ecf-b306-724f46091cf7.png">
<br><br><br>

5. From **Salesforce Setup**, search **Marketing App Extension** and click on **Email Validator** app:
* Find the **ZeroBounce** service and activate it by editing the corresponding Action Type:
<img width="650" alt="Email Validator - Marketing App Extension" src="https://user-images.githubusercontent.com/117530343/208313666-43d97374-3ded-4a25-a7ad-bd87b182e957.png">


![doc_emailvalidator_zerobounce](https://user-images.githubusercontent.com/104425540/209355786-65dc9329-c442-405a-a3ad-53615be9ef9f.jpeg)



<img width="400" alt="External Action Activation" src="https://user-images.githubusercontent.com/117530343/208313772-d828858d-a96f-46d3-ad04-9dac2946acd3.png">
<br><br><br><br>

6. From **Activity Type** related list, click on **New** and create a record with the following values:

Activity Name: **Email Approved (Zerobounce)** (this is just a label and you can name it as you want)

API Name: **Email_Approved_Zerobounce** (IMPORTANT: it MUST be spelled exactly like this)

<br>TODO: Update image<br>
<img width="650" alt="Activity Type - Abstract" src="https://user-images.githubusercontent.com/117530343/208314136-13118f5a-3fe6-415c-9c97-5d000464e025.png">
<br><br><br><br>

7. Assign the Marketing App Extension to all relevant Business Units:
<img width="650" alt="Email Validator - Business Unit Assignment" src="https://user-images.githubusercontent.com/117530343/208314297-84784a42-dbe9-41db-aff9-704f7715922d.png">
<br><br><br><br>

8. If not yet done, create a [Connected App for Pardot](https://github.com/SalesforceLabs/EmailValidator/wiki/1.-Setup-Guide#4-pardot-connected-app)