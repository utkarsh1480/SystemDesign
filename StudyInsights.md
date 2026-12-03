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
Strict DTOs are data validation structures that define exactly which fields a client can send to an API. They reject unknown fields, validate data types and prevent unauthorized or manipulated data from entering the backend. In EcoLoom, we use Zod .strict() schemas for this purpose.


### Snapshot – Short Notes
```
1. Definition
A snapshot is an immutable copy of data captured at a particular point in time.

In simple words, it preserves the original data even if the actual data changes later.
2. Real-world example (EcoLoom)
A customer purchases a T-shirt for ₹999.

At the time of order creation, EcoLoom saves a snapshot:
Field	Value
Product name	Black T-shirt
Price	₹999
Quantity	2
Total	₹1,998

After 10 days, the seller changes the product price to ₹1,299.

The old order will still show ₹999 because its snapshot preserves the original purchase details.
3. How does it work?
1. Customer places an order.
2. Backend fetches current product details.
3. Backend copies product and pricing information into the order.
4. The snapshot is stored in the Orders collection.
5. Later product updates do not change the historical order.
4. What information does EcoLoom snapshot?
- Product title and SKU.
- Product variant and image.
- Seller ID.
- Unit price and quantity.
- Discount allocation.
- Tax rate and tax amount.
- Line total.
- Delivery address.
- Applied coupon terms.
5. Why is snapshot important?
- Preserves original purchase details.
- Maintains accurate invoices.
- Supports correct refunds and returns.
- Prevents historical order data from changing.
- Helps maintain accurate analytics.
6. Implementation
MongoDB / Mongoose supports immutable fields:
title: {
    type: String,
    immutable: true
}


This prevents normal Mongoose updates from changing that field after creation.
7. Interview-ready answer
A snapshot is an immutable copy of data captured at a specific point in time. In e-commerce, snapshots preserve product details, prices, taxes, discounts and delivery addresses at the time of purchase. This ensures that future changes to the original data do not affect historical orders, invoices or refunds.
```

ON DELETE CASCADE is a referential integrity feature in relational databases that automatically deletes child records when their referenced parent record is deleted.

@@unique([cartId, productId]) creates a composite unique constraint to prevent the same product from appearing multiple times in the same cart. @@index([cartId]) and @@index([productId]) create indexes to improve query performance when searching cart items by cart or product.

```JS
user   User    @relation(fields: [userId], references: [id], onDelete: Cascade) what this line means : This Prisma relation connects the current model to the User model. The userId field acts as a foreign key referencing User.id. The onDelete: Cascade option ensures that when a User is deleted, the associated child record is automatically deleted.

```
```
Enum (Enumeration) is a data type that defines a fixed set of predefined values. It restricts a field to accepting only those allowed values, improving data consistency and preventing invalid inputs. : 
Real-world EcoLoom example
Suppose EcoLoom has two coupons:
Coupon	discountType	value
SAVE20	PERCENT	20
FLAT100	FLAT	100
```

Real-world example: When a customer opens their shopping cart, we need both cart information and the products inside it. include: { items: true } helps fetch both in one Prisma query.

One important point: include fetches related records, not necessarily product details. If CartItem has a relation to Product, you can also write:

```
in is a filter operator that checks whether a field's value matches any value in a given array.

Let's understand:
where: {
  id: {
    in: productIds
  }
}

```
```
Example: Cart hydration
Suppose your database returns cart items like this:
const cartItems = [
  { productId: "P101", quantity: 2 },
  { productId: "P102", quantity: 1 }
];


This data contains only product IDs and quantities. It doesn't contain product names, prices or images.

After hydration, you get:
const hydratedCart = [
  {
    productId: "P101",
    name: "Cotton T-Shirt",
    price: 500,
    quantity: 2,
    image: "tshirt.jpg"
  },
  {
    productId: "P102",
    name: "Jeans",
    price: 1200,
    quantity: 1,
    image: "jeans.jpg"
  }
];


Now the cart has all the information needed to display products.
How does it happen?
1. Fetch cart items from the database.
2. Extract their product IDs.
3. Fetch matching products using Prisma's in operator.
4. Combine product details with cart quantities.
5. Return the hydrated cart to the frontend.
Hydration is the process of enriching basic data with additional information, often by fetching related database records.
```

```
.refine() is a Zod method used to implement custom validation logic. Here, it ensures that an object contains at least one field before allowing the request to proceed.
One important point: This checks that at least one key exists, not that its value has actually changed. Also, it works as intended here because the schema fields are optional.
```
### Populate "Populate in Mongoose is used to retrieve referenced documents from another collection and replace their ObjectId references with actual document data."

Remember: Populate does not permanently insert user details into the Order collection. It fetches the related information when you execute the query.
```
1. Suppose we have two collections
User collection
{
  _id: "U101",
  name: "Utkarsh",
  email: "utkarsh@gmail.com"
}


Order collection
{
  _id: "O101",
  user: "U101",
  totalAmount: 2000
}


Notice that the Order collection stores only the user's ID (U101), not the complete user details.
2. Without populate()
const order = await Order.findById("O101");


Result:
{
  _id: "O101",
  user: "U101",
  totalAmount: 2000
}


You only get the user ID.
3. With populate()
const order = await Order.findById("O101")
  .populate("user");


Result:
{
  _id: "O101",
  user: {
    _id: "U101",
    name: "Utkarsh",
    email: "utkarsh@gmail.com"
  },
  totalAmount: 2000
}


Now you get the complete user information instead of just the ID.
4. How does Mongoose know which collection to fetch?
You define a reference in your schema:
const orderSchema = new mongoose.Schema({
  user: {
    type: mongoose.Schema.Types.ObjectId,
    ref: "User"
  },
  totalAmount: Number
});


Here:
- ObjectId → Stores the referenced document's ID.
- ref: "User" → Tells Mongoose which model to fetch data from.
- .populate("user") → Fetches the referenced User documen

```
### Transctions
```
Bro, Prisma Transaction ($transaction) allows you to execute multiple database operations as one unit.

The main idea is: Either all operations succeed, or none of them are saved.

Let's understand with your EcoLoom address example.
1. Without transaction
Suppose a customer wants to make their Office address the default address.

Two operations are required:
// Step 1: Remove default from all addresses
await prisma.address.updateMany({
  where: { userId },
  data: { isDefault: false }
});

// Step 2: Set selected address as default
await prisma.address.update({
  where: { id: addressId },
  data: { isDefault: true }
});


Problem: Imagine Step 1 succeeds, but Step 2 fails.

Now all addresses have isDefault: false.

Your database is in an inconsistent state.
2. With Prisma transaction
We wrap both operations inside $transaction.
await prisma.$transaction(async (tx) => {

  // Step 1
  await tx.address.updateMany({
    where: { userId },
    data: { isDefault: false }
  });

  // Step 2
  await tx.address.update({
    where: { id: addressId },
    data: { isDefault: true }
  });

});


Notice one important difference:
- prisma.address becomes tx.address.
- tx represents the transaction client.
3. How does it work internally?
Transaction flow
BEGIN TRANSACTION

Database starts a transaction


Operation 1

Set all addresses to false


Operation 2

Set selected address to true


COMMIT

All operations succeed. Save changes.


ROLLBACK

An operation fails. Undo transaction changes.




You don't need to manually write COMMIT or ROLLBACK. Prisma handles this for interactive transactions.
4. Two types of Prisma transactions
A. Sequential transactions

When you have multiple independent queries:
const [users, products] = await prisma.$transaction([
  prisma.user.findMany(),
  prisma.product.findMany()
]);


Both queries execute as part of one transaction.

B. Interactive transactions

When one operation depends on another:
await prisma.$transaction(async (tx) => {
  const user = await tx.user.create({
    data: { name: "Utkarsh" }
  });

  await tx.profile.create({
    data: { userId: user.id }
  });
});


Here, the profile needs the ID generated by the user creation, so we use the callback form.
5. Important concepts
Term	Meaning
Transaction	Group of database operations
BEGIN	Start transaction
COMMIT	Permanently save changes
ROLLBACK	Undo transaction changes
Atomicity	All succeed or none succeed
```

```
PI testing mein -b cookies.txt ka kya meaning hai?
Ab maan lo tum Postman ya terminal ke bajaye curl se API test kar rahe ho.

Problem: Browser ki tarah curl automatically tumhare login cookies manage nahi karega, jab tak tum cookie handling configure na karo.

Isliye -c aur -b use karte hain.

Step 1: Login karo aur cookie save karo.
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@gmail.com","password":"123456"}' \
  -c cookies.txt


Yahan:

-c cookies.txt = Server se milne wali cookies ko file mein save karo.

Step 2: Protected API call karo.
curl http://localhost:5000/api/user/profile \
  -b cookies.txt


Yahan:

-b cookies.txt = Cookies file se cookies read karo aur request ke saath bhejo.
5. Complete authentication flow
1. User Login

Email + Password


2. Backend generates JWT


3. Token stored in HTTP-only cookie


4. Axios sends cookie automatically

withCredentials: true


5. Backend verifies JWT

req.cookies.token


Access Granted

6. Ek important baat
Tumhare backend mein ye middleware bhi hona chahiye:
app.use(cookieParser());


Aur CORS mein:
app.use(cors({
  origin: "http://localhost:5173",
  credentials: true,
}));


Final takeaway:

Tumhara Axios client already correct hai because withCredentials: true cookies ko cross-origin requests mein include karne ki permission deta hai (browser cookie policies ke subject to).

Lekin jab tum manually curl se API test karoge, toh login ke baad cookie save aur next request mein send karni padegi using -c cookies.txt and -b cookies.txt.
```

