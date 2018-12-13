Identity Guard supports programatic enrollment and cancelation with our partners.

## Pre-requirements
In order to use the Identity Guard Enrollment API the following must happen:

1. We maintain a whitelist of IPs that we allow to hit our APIs. So we will need a list of possible IPs to whitelist to allow traffic (we can provide a list of our IPs if this is required on your end as well)
1. In order to deliver webhooks back to your application we will require the application URLs along with authentication/authorization information that will accept our webhooks
1. Basic authentication credentials and API Key will be provisioned on request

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
