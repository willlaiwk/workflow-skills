# Tests — good, bad, and what to mock

Examples are TypeScript; the rules are language-agnostic.

## Good

Test through real interfaces, not mocks of internal parts.

```typescript
// GOOD: observable behaviour, public API only
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

- Verifies what a caller cares about
- Survives internal refactors
- Describes WHAT, not HOW
- One logical assertion

## Bad

**Implementation-detail** — coupled to internal structure.

```typescript
// BAD: asserts on a collaborator's call
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

Red flags: mocking internal collaborators, testing private methods, asserting on call counts or order, a name that describes HOW.

**Side-channel verification** — bypasses the interface to check the result.

```typescript
// BAD
test("createUser saves to database", async () => {
  await createUser({ name: "Alice" });
  const row = await db.query("SELECT * FROM users WHERE name = ?", ["Alice"]);
  expect(row).toBeDefined();
});

// GOOD
test("createUser makes user retrievable", async () => {
  const user = await createUser({ name: "Alice" });
  expect((await getUser(user.id)).name).toBe("Alice");
});
```

**Tautological** — the expected value restates the implementation.

```typescript
// BAD: expected is recomputed the way the code computes it
const expected = items.reduce((sum, i) => sum + i.price, 0);
expect(calculateTotal(items)).toBe(expected);

// GOOD: expected is an independent literal
expect(calculateTotal([{ price: 10 }, { price: 5 }])).toBe(15);
```

## When to mock

Mock at **system boundaries** only: external APIs, time, randomness, sometimes the file system, sometimes the database (prefer a test database).

Never mock your own modules, internal collaborators, or anything you control. A mock there is a bet that the internals won't change — and the whole point of testing at seams is that they will.

### Designing for mockability

**Inject the boundary.** Pass external dependencies in rather than constructing them inside:

```typescript
// Easy to mock
const processPayment = (order, paymentClient) => paymentClient.charge(order.total);

// Hard to mock
const processPayment = (order) => new StripeClient(process.env.STRIPE_KEY).charge(order.total);
```

**Prefer SDK-shaped interfaces over one generic fetcher.** `api.getUser(id)` / `api.createOrder(data)` each mock to one shape; a single `api.fetch(endpoint, options)` forces conditional logic into every test's setup and hides which endpoints a test exercises.
