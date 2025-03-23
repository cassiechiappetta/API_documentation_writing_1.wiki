This is my technical writing portfolio

# How to connect to Stripe API
## What is Stripe?
Stripe is an accessible platform that provides tools for businesses to accept payments, manage finances, and APIs for easily integrating payment processing onto a website.
## How to connect to the Stripe API
To connect to the Stripe API 
 1. Use [this website](https://dashboard.stripe.com/login) and register for an account if you do not have one already. 
 2. Once logged onto Stripe, use the search bar at the top of the screen and look for Developer -> API key and click on it. The API key is used to authenticate to the desired platform. 
 3. Under Standard Keys, look for Secret key. You may have to click on the words Secret key to reveal it, then click on the key itself to copy to clipboard. 
## How to authenticate to the Stripe API
 1. Obtain API key
Stripe API supports the following type of authentication:
  - Basic auth, bearer token, JWT Bearer, Digest Auth, OAuth 1.0 and 2.0, Hawk Authentication, AWS Signature, NTLM Authentication, API Key, Akamai EdgeGrid, and ASAP (Atlassian)  
  - An example of this may look like  
  Bearer token: sk_test_51R5anpCZWTkrzq698HGC1Phup7MaAPfQVqlCAH1i951zJJ7bTRTMKtOekVYvZV2bnfHKWE88fniBOEZm6X5EPCBa00dVnNlaAZ
  2. Connect to desired platform such as Postman using Secret key as authentication 
## Requests and responses of the Stripe API
 1. Requests may be 
- Creating a payment intent and charging a customer's card
- Retrieving a payment and checking the status of a charge
- Refunding a payment to return money to a costumer
- Listing transactions to view payment history
- Creating a customer to store payment details for future transactions
 2. Responses may be 
- Successful payment or refund 
- Successfully viewing the status of a charge and a list of transactions 
- Failure of payment if a card does not have the necessary funds
- Failure of payment if Stripe does not accept their card type 
## Functionality
What can you do with this Stripe API?  
As a developer, you can use the stripe API to 
 - Check the balance on a credit card
 - Sell a product or a subscription by collecting payments through a link or invoice
 - Create reports such as with revenue recognition
 - Test integrations in a sandbox environment  
and more
### Example: balance 
#### Request: You can use the balance request to find the amount available on a credit card
 1. Use the GET operation
 2. Endpoint for this operation is **{{baseUrl}}/v1/balance**
 
#### Response: returned in standard code
1. Response code '200 OK'  
```
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}
```
2. Response 'Code 400 Bad request'
```{
  "error": {
    "code": "parameter_unknown",
    "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
    "message": "Received unknown parameter: paraameter1",
    "param": "paraameter1",
    "request_log_url": "https://dashboard.stripe.com/test/logs/req_x8ZIU8Z4rRXURO?t=1742690038",
    "type": "invalid_request_error"

```
#### Parameters 
1. Authentication parameters: these parameters are required for authentication when making API requests
 - Authorization (string): The API key used for authentication, typically passed as a Bearer token in the request header.
 - api_key (string): The secret key obtained from the Stripe dashboard, used for authenticating API requests.
2. Payment Intent Parameters: parameters used when creating a payment intent 
- amount (integer, required): The amount to be charged in the smallest currency unit (e.g., cents for USD).
- currency (string, required): The currency of the payment
- source_types (string, optional): The payment source
 