## Creating Refund
```javascript
var refundDetails = {
  paymentId: <payment_id>,
  reason: 'Delivered item is different from what was ordered.',
  totalAmount: {
   amount: 10,
   currency: 'PHP'
  }
};
paymentVault.refund.create(refundDetails)
```

See [Payment Vault: Refund Payment Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/refund-payment/refund-endpoints/refund-payment)
for the returned object.
  

## Retrieving Refunds of Payment
```javascript
paymentVault.refund.list(paymentId)
```

See [Payment Vault: Retrieve Payment Refunds Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/refund-payment/refund-endpoints/get-refunds-of-payment)
for the returned object.
  

## Retrieving Refund Information
```javascript
paymentVault.refund.retrieve(<payment_id>, <refund_id>)
```

See [Payment Vault: Retrieve Payment Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/refund-payment/refund-endpoints/get-refund-information)
for the returned object.
