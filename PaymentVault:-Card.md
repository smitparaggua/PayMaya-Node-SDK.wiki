## Vaulting a Card
Registers a card to a customer.
```javascript
var customerDetails = {
  paymentTokenId: <payment_token_id>,
  isDefault: true,
  redirectUrl: {
    success: 'http://shop.server.com/success?id=123',
    failure: 'http://shop.server.com/failure?id=123',
    cancel: 'http://shop.server.com/cancel?id=123'
  }
};
paymentVault.card.create(<customer_id>, customerDetails);
```
`customer_id` will be registered as the owner of the card and `payment_token_id` is the payment
token that points to the card details. `redirectUrl` will be used as target endpoints after
card verification (eg. 3DS).

See [Payment Vault: Vaulting a Card Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/card-vault/cards/vault-a-card)
for the returned object.


## List Customer Cards
```javascript
paymentVault.card.list(<customer_id>)
```

See [Payment Vault: List Customer Cards Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/card-vault/cards/list-all-cards)
for the returned object.


## Retrieve Card
```javascript
paymentVault.card.retrieve(<customer_id>, <card_token_id>)
```

See [Payment Vault: Retrieve Customer Card Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/card-vault/cards/get-card-details)
for the returned object.


## Update Card
```javascript
var updates = { isDefault: true };
paymentVault.card.update(<customer_id>, <card_token_id>, updates)
```

See [Payment Vault: Update Card Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/card-vault/cards/update-card)
for the returned object.


## Delete Card
```javascript
paymentVault.card.destroy(<customer_id>, <card_token_id>)
```

See [Payment Vault: Delete Card Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/card-vault/cards/delete-card)
for the returned object.
