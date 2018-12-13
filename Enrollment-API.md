Identity Guard supports programatic enrollment and cancelation with our partners.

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

## API Authentication and Authorization
The Enrollment API only communicates over TLS and utilizes Basic Authentication.  Along with Basic Authentication the Enrollment API also requires an API key (sent via the X-API-KEY header) with every request.

    X-API-KEY: 989cf7be23bc4df48691e4584f6dc6e9
    Authorization: Basic cGFydG5lcnVzZXJuYW1lOnBhcnRuZXJwYXNzd29yZA==

### Enrollment Request
