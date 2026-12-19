# StripeInvoicesToImport

Import paid Stripe invoices for the customer and create a commission for each. Pass `all` to import every unimported, paid invoice, or an array of Stripe invoice IDs to import only those invoices. Refunded invoices are not imported. When not provided, create a single manual sale event using `sale.amount`. If the customer has no email after the request, it is taken from the customer's latest paid Stripe invoice that has one. If the request sends no `customer.name` and the customer has no name yet, the invoice's customer name is used instead of the email or a random name.


## Supported Types

### `operations.StripeInvoicesToImport1`

```python
value: operations.StripeInvoicesToImport1 = /* values here */
```

### `List[str]`

```python
value: List[str] = /* values here */
```

