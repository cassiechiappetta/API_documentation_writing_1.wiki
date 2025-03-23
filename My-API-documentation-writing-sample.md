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
You can use the balance request to find the amount available on a credit card
 1. Use the GET operation
 2. Endpoint for this operation is **{{baseUrl}}/v1/balance**
