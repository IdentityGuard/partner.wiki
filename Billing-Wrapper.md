# Identity Guard with Watson - Billing Wrapper

This Microsoft .NET class library is developed to allow partners to tokenize a credit card and pass the token as part of the BillingInfo object to Identity Guard via the enrollment API.  The library is a thin wrapper that abstracts and masks the billing vendor used by Identity Guard with Watson therefore removing the dependency between our partners and a specific billing vendor.

The library is lightweight and can be reference directly in any .NET application running version 4.5 or above.

# Installation Instructions

Run the "Intersections.Billing.Setup.msi" or "setup.exe" provided under the folder "Intersections.Billing.Setup\Release" and follow the installation instructions. By default the application is installed in “program files” but the location can be changed in the installation location dialog box. After the application is installed at the desired location, reference "Intersections.Billing.dll" from the .Net project - > Add Reference.

# Sample Client Code

The following sample code shows how to use the library to tokenize a credit card using the .NET library.

```csharp
using Intersectionc.Billing;
using Intersections.Billing.Model;
 
private async void method() 
{
  TokenRequest request = new TokenRequest(cardNumber, expirationYear, expirationMonth, cardCVV
            , firstName, lastName, street1, city, state, postalCode, country);
 
  BillingToken billingToken = new BillingToken();            
  bool isPreProd = true;    // read from config file or as desired        
 
  TokenResponse response = await billingToken.get(request, isPreProd);
 
  BillingInfo billingInfo = response.billingInfo;
  //use this billingInfo as desired
 
  if (response.errors != null)
  {                
    foreach (var error in response.errors)
    {                    
        // process errors as desired
    }            
  }
 
}
```

# Test Application

The library comes with a small desktop application that can be used to test the overall setup. To install the testing application, run "Intersections.Billing.Test.Setup.msi" under the folder "Intersections.Billing.Test.Setup\Release" and follow the installation instructions to modify the default install location (program files). 
Once the application is installed, run the "Intersections.Billing.Test.exe" application which will open a form to provide test data and simulate different scenarios.

# Test data
https://docs.recurly.com/docs/test

# Troubleshooting

The BillingToken.get() method returns an instance of TokenResponse object. It contains billingInfo object and the list of error object. If the call succeeded, the "billingInfo" will be populated with the billingInfo value . If the call fails for any reason, the response will contain the list of errors explaining the field names and error messages. The "billingInfo" will be null in the failure scenario.

## Sample Error Response
```javascript
{
"billingInfo":null,
"errors":
    [
    { "field":"cardNumber","message":"Number is not a valid credit card number"},
        { "field":"firstName","message":"First Name is required"}
    ]
}
```
## Sample Success Response
```javascript
{  
   "billingInfo":{  
      "token":"ECw34O4vhdUVhwkGoXV7JA",
      "useHomeAddress":false,
      "address":{  
         "street1":"3901 Stonecroft Blvd",
         "street2":null,
         "city":"Chantilly",
         "state":"VA",
         "zip":"20151"
      },
      "creditCard":{  
         "expirationMonth":"06",
         "expirationYear":"2019",
         "type":"mastercard",
         "lastFour":"1111"
      }
   }
},
"errors": null
}
```