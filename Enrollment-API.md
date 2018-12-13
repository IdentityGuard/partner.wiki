Identity Guard supports programatic enrollment and cancelation with our partners.

## Pre-requirements
In order to use the Identity Guard Enrollment API the following must happen:

1. We maintain a whitelist of IPs that we allow to hit our APIs. So we will need a list of possible IPs to whitelist to allow traffic (we can provide a list of our IPs if this is required on your end as well)
1. In order to deliver webhooks back to your application we will require the application URLs along with authentication/authorization information that will accept our webhooks
1. Basic authentication credentials and API Key will be provisioned on request