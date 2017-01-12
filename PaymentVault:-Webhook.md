## Registering Webhook
```javascript
var webhookDetails = {
  name: '3DS_PAYMENT_SUCCESS',
  callbackUrl: 'http://shop.someserver.com/success'
};
paymentVault.webhook.create(webhookDetails)
```

See [Payment Vault: Register Webhook Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/webhooks/webhook-endpoints/register-webhook)
for the returned object.


## Listing Registered Webhooks
```javascript
paymentVault.webhook.list()
```

See [Payment Vault: List Webhooks Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/webhooks/webhook-endpoints/list-all-registered-webhooks)
for the returned object.


## Retrieving Webhook
```javascript
paymentVault.webhook.retrieve(<webhook_id>)
```

See [Payment Vault: Retrieve Webhook Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/webhooks/webhook-endpoints/get-registered-webhook)
for the returned object.


## Updating Webhook
```javascript
var updates = {
  name: 'CHECKOUT_SUCCESS',
  callbackUrl: 'http://shop.otherserver.com/success'
};
paymentVault.webhook.update(<webhook_id>, updates)
```

See [Payment Vault: Update Webhook Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/webhooks/webhook-endpoints/update-webhook)
for the returned object.


## Deleting Webhook
```javascript
paymentVault.webhook.destroy(<webhook_id>)
```

See [Payment Vault: Delete Webhook Reference]
(https://developers.paymaya.com/docs/e/payments#/reference/webhooks/webhook-endpoints/delete-webhook)
for the returned object.
