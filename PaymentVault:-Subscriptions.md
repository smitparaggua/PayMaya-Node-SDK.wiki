## Creating Subscription
Used to create a subscription plan.
```javascript
var subscriptionDetails = {
  "description": "Test subscription",
  "interval": "DAY",  // accepted values: 'DAY', 'MONTH', 'YEAR'
  "intervalCount": 1,
  "startDate": "2016-07-07",
  "endDate": null,
  "totalAmount": { "amount": 100, "currency": "PHP" }
};
paymentVault.subscription.create(<customer_id>, <card_token_id>, subscriptionDetails)
```

See [Payment Vault: Create Subscription Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/subscriptions/subscriptions-endpoints/create-subscription)
for the returned object.


## Listing Subscriptions
```javascript
paymentVault.subscription.list(<customer_id>, <card_token_id>)
```

See [Payment Vault: List Subscriptions Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/subscriptions/subscriptions-endpoints/list-all-subscriptions)
for the returned object


## Retrieving Subscriptions
```javascript
paymentVault.subscription.list(<subscription_id>)
```

See [Payment Vault: Retrieve Subscription Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/subscriptions/subscriptions-endpoints/get-subscription)
for the returned object


## Retrieving Subscription Payments
Lists payment history of the subscription.
```javascript
paymentVault.subscription.retrievePayments(<subscription_id>)
```

See [Payment Vault: Retrieve Subscription Payments Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/subscriptions/subscriptions-endpoints/get-subscription-payments)
for the returned object


## Cancelling Subscription
```javascript
paymentVault.subscription.cancel(<subscription_id>)
```

See [Payment Vault: Cancel Subscription Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/subscriptions/subscriptions-endpoints/cancel-subscription)
for the returned object
