## Creating Payment
There are two ways to create a payment. One Time Payment is used for payments using an unsaved card.
Another way is by referencing a saved customer card.

### One Time Payment (OTP)
This requires providing a payment token and buyer information.
```javascript
paymentVault.payment.create({
  paymentTokenId: <payment_token_id>,
  totalAmount: { amount: 100, currency: 'PHP' },
  buyer: {
    firstName: 'Ysa',
    middleName: 'Cruz',
    lastName: 'Santos',
    contact: { phone: '09123456789', email: 'test@example.com' },
    billingAddress: {
      line1: '9F Robinsons Cybergate 3',
      line2: 'Pioneer Street',
      city: 'Mandaluyong City',
      state: 'Metro Manila',
      zipCode: '12345',
      countryCode: 'PH'
    }
  }
});
```

See [Payment Vault OTP Reference](https://developers.paymaya.com/docs/e/payments#/reference/tokenized-payments/paymenttokens/create-payment) for the returned object.


### Payment with Vaulted Card
This requires providing a customer ID and card token ID (no payment token ID and buyer information).
```javascript
paymentVault.payment.create({
  customerId: <customer_id>,
  cardId: <card_token_id>,
  totalAmount: { amount: 150, currency: 'PHP' }
});
```

See [Payment Vault: Card Vault Payment Reference](https://developers.paymaya.com/docs/e/payments#/reference/card-vault/payments/create) for the returned object.

## Retrieving Payment
```javascript
paymentVault.payment.retrieve(<payment_id>);
```

See [Payment Vault: Retrieve Payment Reference](https://developers.paymaya.com/docs/e/payments#/reference/tokenized-payments/payments/get) for the returned object.


## Void Payment
```javascript
paymentVault.payment.void(<payment_id>, <reason>);
```

See [PaymentVault: Void Payment Reference](http://developers.paymaya.com/docs/e/payments#/reference/void-payment/void-endpoint/void-payment) for the returned object.
