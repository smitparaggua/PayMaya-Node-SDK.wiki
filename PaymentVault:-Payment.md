## Creating Payment
There are two ways to create a payment. One Time Payment is used for payments using an unsaved card.
Another way is by referencing a saved customer card.

### One Time Payment
This requires providing a payment token and buyer information.
```
var paymentVault = require('paymaya-node-sdk').initPaymentVault(...)
paymentVault.payment.create({
  paymentTokenId: tokenId,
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

See [Payment Vault API](https://developers.paymaya.com/docs/e/payments#/reference/tokenized-payments/paymenttokens/create-payment) for the returned object.