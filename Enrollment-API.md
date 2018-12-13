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

## Enrollment Request
The partner API based enrollment flow starts with the enrollment request. This step is an HTTP POST request with the user data issued by the partner to the provided IGWW enrollment API, below is the format of the request:

Method | URL
------ | ---
POST | https://api.identityguard.com/company/enrollments

### Fields

Name | Validation
---- | ----------
companyUserId | <ul><li>Cannot be null</li><li>Cannot exceed 40 characters</li><li>companyUserId is unique for a given partner’s active user in IGWW system</li></ul>
offerCode | <ul><li>Cannot be null</li><li>Cannot exceed 36 characters</li></ul>
name | <ul><li>First and last name are required</li><li>First name and last name must be between 2 and 40 characters</li><li>First name, last name and middle name may only contain letters, spaces, apostrophes, and hyphens</li><li>Middle name cannot be more than 40 characters</li><li>Suffix is optional and accepts the following values:<ul><li>Jr.</li><li>Sr.</li><li>II</li><li>III</li><li>IV</li><li>V</li></ul></li></ul>
address | <ul><li>Street1 address is required</li><li>Street1 address must be at least 3 characters</li><li>Street1 and street2 address may only contain letters, numbers, spaces, periods, apostrophes, and hyphens</li><li>Street1 and street2 address cannot be more than 40 characters</li><li>City is required</li><li>City must be at least 2 characters</li><li>City may only contain letters, numbers, spaces, periods, apostrophes, and hyphens</li><li>City cannot be more than 40 characters</li><li>State is required. This field accepts the state abbreviation</li><li>Zip code is required</li><li>Zip code must be 5 numbers</li></ul>
phoneNumber | <ul><li>Phone must be exactly 10 characters long</li></ul>
birthDate | <ul><li>Birth Date is required</li><li>You must be at least 18 years old to enroll</li><li>Birth Date cannot be set in the future</li><li>Birth Date must be in the format yyyy-mm-dd</li></ul>
ssn | <ul><li>Social Security Number is required</li><li>Social Security Number must be 9 digits</li></ul>
emailAddress | <ul><li>Email address is required</li><li>Email address must be in the format xxx@xxx.xxx</li></ul>
authorizations | <ul><li>It has to have at least one authorization</li><li>Authorization type is required. Acceptable values are DIGITAL_SIGNATURE, WET_SIGNATURE, BILLING</li><li>Accepted at is required</li><li>Accepted at is an [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) formatted timestamp</li></ul>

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
        "zip": "<zip 5 digit>"
      },
      "ssn": "<customer's 9 digit social security number>",
      "phoneNumber": "<customer's 10 digit phone number>",
      "birthDate": "<customer's date-of-birth yyyy-mm-dd>",
      "billingInfo": {
        "token": "<created from Billing Wrapper>",
        "address": { (optional)
          "street1": "<street one>",
          "street2": "<street two>",
          "city": "<city>",
          "state": "<state abbreviation>",
          "zip": "<zip 5 digit>"
        },
        "useHomeAddress": <boolean> (defaults to false)
      },
      "emailAddress": "<customer's email address>",
      "authorizations": [{
        "type": "<authorization type>",
        "acceptedAt": "<accepted at timestamp>"
      }]
    }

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