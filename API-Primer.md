Identity Guard supports programatic integration with our partners.

## Pre-requirements
In order to use the Identity Guard Partner API the following must happen:

1. We maintain a whitelist of IPs that we allow to hit our APIs. So we will need a list of possible IPs to whitelist to allow traffic (we can provide a list of our IPs if this is required on your end as well)
1. In order to deliver webhooks back to your application we will require the application URLs along with authentication/authorization information that will accept our webhooks
1. Basic authentication credentials and API Key will be provisioned on request

## API Authentication and Authorization
The Partner API only communicates over TLS and utilizes Basic Authentication.  Along with Basic Authentication the Partner API also requires an API key (sent via the X-API-KEY header) with every request.

    X-API-KEY: 989cf7be23bc4df48691e4584f6dc6e9
    Authorization: Basic cGFydG5lcnVzZXJuYW1lOnBhcnRuZXJwYXNzd29yZA==
