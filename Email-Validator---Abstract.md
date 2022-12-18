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

## Email Validation Rule
We send the email address of the Pardot Prospect and we receive a numeric "**Quality Score**" [between 0 and 1]<br/>
If the Prospect's quality score is below 50% (0.5), we consider it as **potential spam**.

_TODO: In the future release the threshold will be configurable._

## Email Validator Configuration
  * Email Validation Rule
  * Configuration
  * Set API key in CMT
  * External Action
    * Activate packaged version
    * Create a new one using invocable action
  * Configure External Activity
  * Business Unit Assignment
