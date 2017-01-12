## Creating Payment Tokens
```javascript
var cardDetails = {
  number: '5123456789012346', // card number
  expMonth: '05',
  expYear: '2017',
  cvc: '111'	
};
paymentVault.paymentToken.create(cardDetails)
```

See [Create Payment Token API]
(https://developers.paymaya.com/docs/e/payments#/reference/tokenized-payments/paymenttokens/create)
for the returned object.
