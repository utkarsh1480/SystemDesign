```
1. Definition
Idempotency is a property where performing the same operation multiple times produces the same result as performing it once.

In simple words: Prevents duplicate operations when the same API request is sent multiple times.
2. Real-world example (EcoLoom)
A customer clicks the Place Order button three times due to slow internet.
- Without idempotency: 3 orders may be created.
- With idempotency: Only 1 order is created; subsequent requests return the existing result.
3. How does it work?
1. Frontend generates a unique Idempotency Key.
2. Sends the key with the API request.
3. Backend checks whether the key was already processed.
4. If processed, return the previous result.
5. Otherwise, process the request and save the result.
Example:
POST /api/checkout/confirm
Idempotency-Key: abc-123


4. Database implementation
Use a unique compound index:
OrderSchema.index(
  { customerId: 1, idempotencyKey: 1 },
  { unique: true }
);


This prevents duplicate orders for the same customer and key.
5. Where is it used in EcoLoom?
- Checkout – Prevent duplicate orders.
- Payments – Prevent duplicate payment processing.
- Webhooks – Prevent processing the same event multiple times.
- Coupons – Prevent duplicate redemption.
- Refunds – Prevent duplicate refunds.
6. HTTP Methods
Method	Idempotent?
GET	Yes
POST	Not necessarily
PUT	Yes
DELETE	Yes

7. Important points
- Idempotency Key uniquely identifies an operation.
- Unique database indexes prevent duplicate records.
- Transactions help maintain data consistency.
- Backend validation is essential; frontend button disabling alone is insufficient.

What if two requests arrive simultaneously?
This is where things become interesting.

Suppose two requests arrive at almost exactly the same time.

Both requests check the database:
- Request A: No existing order found.
- Request B: No existing order found.
Both try to create an order.

Without database-level protection, duplicate orders can happen.

Solution:
1. Use a unique compound index.
2. Perform the order creation and related database operations in a transaction.
3. Handle duplicate-key errors.
4. Return the already-created order for the matching key.
This is why just checking findOne() is not sufficient.

```

