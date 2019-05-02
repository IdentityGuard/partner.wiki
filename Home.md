# Identity Guard With Watson - Partner Integration wiki!
Here you will find useful information regarding partner integration.

FOR IDENTITY GUARD AUTHORIZED USERS ONLY

All Rights Reserved. These materials may not be reproduced in any format without the express written permission of Intersections Inc.

Intersections provides this publication “as is” without warranty of any kind, either express or implied, including, but not limited to, the implied warranties of merchantability or fitness for a particular purpose. Intersections is not responsible for any technical inaccuracies or typographical errors which may be contained in this publication. Changes are periodically made to the information herein, and such changes will be incorporated in new editions of this publication. Intersections may make improvements and/or changes in the product and/or the programs described in this publication

# Content
* Overview
* Use Cases
* Setup
* API Description
* Security
* Billing Wrapper 
* Contact us

# Overview

Identity Guard with Watson is a proactive privacy and identity protection service created by Intersections Inc. We deliver premium solutions to help busy families and individuals take control of their personal and private information. As the need for information protection grows, we continue to provide comprehensive products that enable consumers to react and help protect their personal information from evolving technological threats.

The following documentation provides an overview and a detailed specification of how partners can use the Enrollment API to enroll prospective users into the Identity Guard with Watson service.

# Use Cases

The Enrollment API is primarily used by partners that want to programmatically enroll users into our service.   
The typical use of the API starts with the partner collecting information about users on their self-hosted system or web site.  Collected information will vary based on the product the user will be enrolling into.  Nevertheless, generally speaking, the information required for enrollment include partner information (to uniquely and securely identify the partners), demographic information (e.g. names), requested product information (defines what features will be provided to the user), and billing information when necessary (tokenized info only).

The Enrollment API also provides a programmatic way for partners to receive information back concerning the servicing lifecycle of the users that have enrolled.

The following diagram provides what a generic enrollment scenario looks like.

![](https://github.com/IdentityGuard/partner/blob/master/images/GenericIntegrationScenario.jpeg)

# Setup

In order to use our Enrollment API a number of requirements must be met to access the API, and receive notifications via webhooks. For further information, please follow this link: 

[API Primer](https://github.com/IdentityGuard/partner/wiki/API-Primer).

# API Description

A complete description of the Enrollment API is available by following this link:

[Enrollment API](https://github.com/IdentityGuard/partner/wiki/Enrollment-API)

# Security

This section lists the layers of security implemented for the Partner API.

1. TLSv1.2_2018
1. GeoBlocking
1. API Key
1. Basic Authentication

Please refer to the [API Primer](https://github.com/IdentityGuard/partner/wiki/API-Primer) to find out how to setup the
API Key and Basic Authentication credentials.

# Billing Wrapper

The Enrollment API allows our partner to capture user’s credit card information on their web site, tokenize the card using Identity Guard with Watson’s billing vendor and pass the tokenized card to our system to activate the billing cycle.

This approach increases our security posture and allows us to avoid passing live credit card numbers from a partner’s system to Identity Guard with Watson.

For more information about the Identity Guard with Watson billing wrapper follow this link:

[Billing Wrapper](https://github.com/IdentityGuard/partner/wiki/Billing-Wrapper)

# Contact us

The best way to contact us is to follow the link on our main web site: 

[Identity Guard Web Site](https://www.identityguard.com/contact-us/).

***