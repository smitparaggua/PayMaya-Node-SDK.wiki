## Creating a Customer
```javascript
var customerDetails = {
  firstName: 'Ysa',
  middleName: 'Cruz',
  lastName: 'Santos',
  birthday: '1987-10-10',
  sex: 'F',
  contact: { phone: '+63(2)1234567890', email: 'ysadcsantos@gmail.com' },
  billingAddress: {
    line1: '9F Robinsons Cybergate 3',
    line2: 'Pioneer Street',
    city: 'Mandaluyong City',
    state: 'Metro Manila',
    zipCode: '12345',
    countryCode: 'PH'
  }
}
paymentVault.customer.create(customerDetails);
```

See [Payment Vault: Create Customer Reference]
(http://developers.paymaya.com/docs/e/payments#/reference/card-vault/customers/create-a-customer)
for the returned object.

## Retrieving Customer Details
```javascript
paymentVault.customer.retrieve(<customer_id>);
```

See [Payment Vault: Retrieve Customer Reference]
(http://developers.paymaya.com/docs/e/payments#/reference/card-vault/customers/get-customer-details)
for the returned object.

## Update Customer Details
```javascript
var updates = {
  firstName: 'Ysabelle',
  middleName: 'Cruz',
  lastName: 'Santos',
  birthday: '1987-0101',
  sex: 'F',
  contact: { phone: '+63(2)1234567890', email: 'ysadcsantos@gmail.com' },
  billingAddress: {
    line1: '9F Robinsons Cybergate 3',
    line2: 'Pioneer Street',
    city: 'Mandaluyong City',
    state: 'Metro Manila',
    zipCode: '12345',
    countryCode: 'PH'
  },
  metadata: {}
}
paymentVault.customer.update(<customer_id>, updates);
```

Provided updates will only change provided attributes (eg. if `firstName` is not specified, it will
retain the original value instead of changing to `null`)

See [Payment Vault: Retrieve Customer Reference]
(http://developers.paymaya.com/docs/e/payments#/reference/card-vault/customers/update-customer-details)
for the returned object.

## Deleting Customer Details
```javascript
paymentVault.customer.destroy(<customer_id>);
```

See [Payment Vault: Delete Customer Reference]
(http://developers.paymaya.com/docs/e/payments#/reference/card-vault/customers/delete-customer)
for the returned object.
