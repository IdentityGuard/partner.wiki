Identity Guard supports programatic enrollment and cancellation with our partners.

Please see the [API Primer](https://github.com/IdentityGuard/partner/wiki/API-Primer) for basic information on the Partner API and pre-requisites.

## Flow
The enrollment API flow is composed of two key components:
* *Enrollment Request*: a request that starts the process of onboarding a user into IGWW
* *Enrollment Notification*: the mechanism by which IGWW informs the partner(s) about the enrollment status of its users  

Below is a diagram that shows in high level the steps a partner will follow to enroll a user into IGWW:
![Enrollment Flow](https://github.com/IdentityGuard/partner/blob/master/images/enrollment_flow.png)

1. The partner will send a request to start an enrollment
2. IGWW will validate the request and start the enrollment process
3. After the process is completed, IGWW will notify the partner that the user is on-boarded

And here is a lower-level process diagram:
![Low-level Enrollment Flow](https://github.com/IdentityGuard/partner/blob/master/images/enrollment_process_flow.png)

## Enrollment Request
The partner API based enrollment flow starts with the enrollment request. This step is an HTTP POST request with the user data issued by the partner to the provided IGWW enrollment API, below is the format of the request:

Method | URL
------ | ---
POST | https://api.identityguard.com/company/enrollments

### Billing Wrappers
In order to communicate with our billing vendor we have provided a "Billing Wrapper" so that our partner's do not have to worry about implementing the connection themselves.

Documentation for Billing Wrapper can be found [here](https://github.com/IdentityGuard/partner/tree/master/billingWrapper)

### Fields

Name | Validation
---- | ----------
companyUserId | <ul><li>Cannot be null</li><li>Cannot exceed 40 characters</li><li>companyUserId is unique for a given partner’s active user in IGWW system</li></ul>
offerCode | <ul><li>Cannot be null</li><li>Cannot exceed 36 characters</li></ul>
name | <ul><li>First and last name are required</li><li>First name and last name must be between 2 and 40 characters</li><li>First name, last name and middle name may only contain letters, spaces, apostrophes, and hyphens</li><li>Middle name cannot be more than 40 characters</li><li>Suffix is optional and accepts the following values:<ul><li>Jr.</li><li>Sr.</li><li>II</li><li>III</li><li>IV</li><li>V</li></ul></li></ul>
address | <ul><li>Street1 address is required</li><li>Street1 address must be at least 3 characters</li><li>Street1 and street2 address may only contain letters, numbers, spaces, periods, apostrophes, and hyphens</li><li>Street1 and street2 address cannot be more than 40 characters</li><li>City is required</li><li>City must be at least 2 characters</li><li>City may only contain letters, numbers, spaces, periods, apostrophes, and hyphens</li><li>City cannot be more than 40 characters</li><li>State/Province is required. This field accepts the state abbreviation</li><li>Invalid state or province</li><li>Zip/Postal code is required</li><li>Zip code must be 5 numbers (Country is US)</li><li>Postal code must be 6 characters (Country is CA)</li><li>Postal code can only contain letters and numbers (Country is CA)</li><li>Invalid country (Acceptable values are US and CA)</li></ul>
ssn | <ul><li>Social Security Number is optional</li><li>Social Security Number must be 9 digits</li></ul>
phoneNumber | <ul><li>Phone must be exactly 10 characters long</li></ul>
birthDate | <ul><li>Birth Date is optional</li><li>You must be at least 18 years old to enroll</li><li>Birth Date cannot be set in the future</li><li>Birth Date must be in the format yyyy-mm-dd</li></ul>
billingInfo | <ul><li>billing info is required depending on the partner integration</li><li>token is required if billing info is required and is created with a billing wrapper</li><li>address is required if useHomeAddress is false (same validation as the higher-level address field)</li><li>useHomeAddress defaults to false</li> <li>creditCard information is required</li></ul>
emailAddress | <ul><li>Email address is required</li><li>Email address must be in the format xxx@xxx.xxx</li></ul>
authorizations | <ul><li>It has to have at least one authorization</li><li>Authorization type is required. Acceptable values are DIGITAL_SIGNATURE, WET_SIGNATURE, BILLING</li><li>Accepted at is required</li><li>Accepted at is an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatted timestamp</li></ul>
agentId | <ul><li>Agent Id is optional</li><li>Maximum of 128 characters</li></ul>
language | <ul><li>Language is optional (Required when country is CA)</li><li>Acceptable values are ENGLISH, FRENCH</li></ul>

### Example
    POST https://api.identityguard.com/company/enrollments
    X-API-KEY: <Partner API Key (Provided by IGWW)>
    Authorization: Basic Auth (credentials provided by IGWW)
    Content-Type: application/vnd.identityguard.enrollment.v1+json

    {
      "companyUserId": "<partner's user id>",
      "offerCode": "<offer code provided by IGWW>",
      "name": {
        "first": "<customer's first name>",
        "middle": "<customer's middle name>",
        "last": "<customer's last name>",
        "suffix": "<customer's suffix>"
      },
      "address": {
        "street1": "<street one>",
        "street2": "<street two>",
        "city": "<city>",
        "state": "<state abbreviation>",
        "zip": "<zip 5 digit>",
        "country": <country 2 digit>"
      },
      "ssn": "<customer's 9 digit social security number>",
      "phoneNumber": "<customer's 10 digit phone number>",
      "birthDate": "<customer's date-of-birth yyyy-mm-dd>",
      "billingInfo": {<billingInfo object is created from Billing Wrapper>
        "token": "<hash code>",
        "address": { 
          "street1": "<street one>",
          "street2": "<street two>",
          "city": "<city>",
          "state": "<state abbreviation>",
          "zip": "<zip 5 digit>"
          "country": <country>"
        },
        "creditCard":{  
          "expirationMonth": "<2 digit month>",
          "expirationYear": "<4 digit year>",
          "type": "<visa/mastercard,amex,discover>",
          "lastFour": "<4 digits>"
        },
        "useHomeAddress": <boolean> (defaults to false)
      },
      "emailAddress": "<customer's email address>",
      "authorizations": [{
        "type": "<authorization type>",
        "acceptedAt": "<accepted at timestamp>"
      }],
      "agentId": "<agent information, 128 char max>",
      "language": "<language>"
    }

### Sample Request
[Sample](https://github.com/IdentityGuard/partner/blob/master/files/Sample_Enrollment_Request.txt)

### Enrollment Response
#### Success
If the data is validated successfully, IGWW platform will send an HTTP code of 202 and the content of the response will be in the following format:

    202 Accepted
    Content-Type: application/json

**This does not mean that the enrollment has completed. The IGWW platform will notify the partner when the user is fully on-boarded into the system via webhook.**

#### Failed Validation
If the data fails to validate, IGWW platform will respond with an HTTP code of 400 and the content of the response will be in the following format:

    400 Bad Request
    Content-Type: application/json
    {
      "errors": [<list of validation errors>]
    }

#### Server Error
If there is a server error, IGWW platform will respond with an HTTP code of 500 and the content of the response will be in the following format:

    500 Server Error
    Content-Type: application/json
    {
      "errors": [<list of server errors>]
    }

## Cancel Enrollment
The company can cancel any of its users at any given time by issuing a HTTP DELETE on the resource associated with the user to be terminated. This action will immediate cancel the user from IGWW’s system. Below is the format of the request:

    DELETE https://api.identityguard.com/company/enrollments/<companyUserId>
    X-API-KEY: <Company API Key (Provided by IGWW)>
    Content-Type: application/vnd.identityguard.enrollment.v1+json

### Cancel Enrollment Response
#### Success
IGWW platform will send an HTTP code of 202 and the content of the response will be in the following format:

    202 Accepted
    Content-Type: application/json

**This does not mean that the user has completed termination. The IGWW platform will notify the partner when the user is fully terminated via webhook.**

#### Server Error
If there is a server error, IGWW platform will respond with an HTTP code of 500 and the content of the response will be in the following format:

    500 Server Error
    Content-Type: application/json
    {
      "errors": [<list of server errors>]
    }

## Enrollment Notification
IGWW platform’s enrollment process involves many steps and integrations that can take some time based on the tool set configured for the partner and its associated offer. For that reason, the best mechanism to communicate the status of the enrollment is via webhook calls initiated from IGWW platform to the partner associated with the enrolling user.

The enrollment notification is composed of below types of notifications based on the scenarios:
* Enrollment created - enrollment is created at IGWW platform
* Enrollment token created - enrollment user create password token is created at IGWW platform
* Enrollment success - enrollment was successful (plan got activated) at IGWW platform
* Enrollment activated - enrollment user created password and logged in at IGWW platform
* Enrollment failed - enrollment request failed due to validations or failed during plan activation
* Enrollment cancelled - enrollment was cancelled 
* Enrollment terminated - enrollment got terminated 

Partner can choose which notifications they want to receive. IGWW platform will configure accordingly.
 
For each one of these scenarios IGWW platform will call the partner with the provided partner’s authentication API key and post the data based on the scenario listed above.

### Enrollment Created Notification
This notification is sent after a user is created at IGWW platform. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.created",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type": "enrollment.created",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "createdAt": <user created at timestamp>
      }
    }

### Enrollment Token Created Notification
This notification is sent after a user's created password token is created at IGWW platform. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.token",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type": "enrollment.token",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "url": <user create password url along with token>
      }
    }

### Enrollment Success Notification
This notification is sent after a user is successfully enrolled into IGWW platform and is being monitored. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.success",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type": "enrollment.success",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "enrolledAt": <user enrolled at timestamp>
      }
    }

### Enrollment Activated Notification
This notification is sent when a user, created password and logged in into IGWW platform. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.activated",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type":"enrollment.activated",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "activatedAt": <user activated at timestamp>
      }
    }

### Enrollment Failed Notification
This notification is sent when the system fails to enroll the user into IGWW platform. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.failed",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type":"enrollment.failed",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "errors": [{"<key>": "<message>"}, {"<key>": "<message>"}]
      }
    }

### Enrollment Cancelled Notification
This notification is sent when the enrollment is cancelled and the user no longer active on IGWW platform. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.cancelled",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type":"enrollment.cancelled",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "cancelledAt": <user cancelled at timestamp>,
        "reason": "<cancellation reason>"
      }
    }

### Enrollment Terminated Notification
This notification is sent when the enrollment is terminated and the user no longer active on IGWW platform. Below is a sample notification:

    POST /<partner webhook url>
    Content-Type: application/vnd.identityguard.enrollment.v1+json
    X-API-KEY: <partner api key>
    {
      "requestId": "<unique notification request id>",
      "eventType": "enrollment.terminated",
      "createdAt": <event created at timestamp>,
      "payload": {
        "type":"enrollment.terminated",
        "companyUserId": "<partner provided user identifier>",
        "enrollmentId": "<IGWW platform's unique identifier for the enrollment request>",
        "terminatedAt": <user terminated at timestamp>,
        "reason": "<termination reason>"
      }
    }

### Responding to a webhook notification
To acknowledge receipt of a webhook notification, the partner notification handler endpoint should return a 2xx HTTP status code. All response codes outside this range, will indicate that the notification was not received. If the notification was not successful for any reason, IGWW platform will retry sending the webhook with a backoff until the max retry is reached.
