# Chapter 126 - Build a Storefront with Navigation and Remote Data

This project combines product lists, detail routes, search/filtering, API requests, loading/error states, a cart, and responsive layouts. Use sample or staging product data; a real checkout must use a trusted payment backend and must not collect payment credentials directly in an unsafe client form.

## 1. Define the first version

- display a paginated product catalog;
- search and filter products;
- open a product detail route;
- add/remove products from a cart;
- show loading, empty, offline, and error states;
- keep cart state between relevant screens;
- use a server for authoritative price and inventory.

Do not implement payment processing as a client-only feature.

## 2. Define product types

```tsx
type Product = {
  id: string;
  name: string;
  description: string;
  priceCents: number;
  imageUrl: string;
  available: boolean;
};

type CartLine = { productId: string; quantity: number };
```

Store money as integer minor units (such as cents) to avoid floating-point rounding problems. The server remains authoritative for current price and availability.

## 3. Fetch catalog data

Create a data function that checks HTTP status and validates response shape. Use pagination for large catalogs and cancel stale search requests. Keep loading and error state visible.

```tsx
async function loadProducts(query: string, signal?: AbortSignal): Promise<Product[]> {
  const response = await fetch(`${config.apiBaseUrl}/products?q=${encodeURIComponent(query)}`, { signal });
  if (!response.ok) throw new Error(`Catalog request failed (${response.status})`);
  const value: unknown = await response.json();
  if (!Array.isArray(value)) throw new Error('Catalog response is invalid.');
  return value as Product[]; // Validate each field in production code.
}
```

## 4. Add list and detail routes

Use stable product IDs in route parameters, not list indexes. Validate the ID, load the current product, and show a not-found state if it no longer exists. Share common product card/detail components where appropriate.

## 5. Manage cart state

Cart state is shared by catalog, detail, and cart screens, so keep it in a provider/store scoped to the app. Use reducer actions such as `add`, `remove`, `setQuantity`, and `clear`. Validate that quantity is a positive integer and the item is available before checkout.

```tsx
function cartTotal(lines: CartLine[], products: Product[]): number {
  return lines.reduce((sum, line) => {
    const product = products.find((item) => item.id === line.productId);
    return sum + (product ? product.priceCents * line.quantity : 0);
  }, 0);
}
```

This total is for display only. Recalculate authoritative totals on the server at checkout.

## 6. Handle images and responsive layout

Use correctly sized product thumbnails, meaningful image labels, and placeholders for missing images. Use a responsive list/grid that adapts to window width. Keep card content readable at large text sizes and avoid relying on image alone to identify a product.

## 7. Checkout boundary

The client can submit product IDs and quantities to a server. The server must verify the authenticated user, prices, stock, discounts, shipping, and payment result. Never trust a client-submitted total or store secret payment credentials in the app.

## 8. Test the experience

Test slow network, empty catalog, failed images, unavailable product, changed price, duplicate taps, offline cart, and invalid route IDs. Add unit tests for cart reducer/total and end-to-end tests for browse-to-cart navigation.

## Exercises with answers

### Exercise 1

**Question:** Why store price as integer cents rather than floating-point dollars?

**Answer:** Integer minor units avoid common floating-point rounding errors in money calculations.

### Exercise 2

**Question:** Can the app trust its own cart total for payment?

**Answer:** No. The server must recalculate price, inventory, discounts, and payment amount.

### Exercise 3

**Question:** Why use a product ID in a route instead of an array index?

**Answer:** Catalog ordering and pagination can change; a stable ID identifies the same product.

### Exercise 4

**Question:** How should an unavailable product behave in the cart?

**Answer:** Show that it cannot be purchased, update or remove it with user awareness, and rely on the server's current inventory at checkout.

## Coding challenge: update cart quantity

**Task:** Set a product quantity, removing its cart line when quantity is zero and rejecting invalid values.

**Solved answer:**

```tsx
function setCartQuantity(lines: CartLine[], productId: string, quantity: number): CartLine[] {
  if (!Number.isInteger(quantity) || quantity < 0) throw new Error('Quantity must be a non-negative integer.');
  const without = lines.filter((line) => line.productId !== productId);
  return quantity === 0 ? without : [...without, { productId, quantity }];
}

setCartQuantity([{ productId: 'p1', quantity: 2 }], 'p1', 0); // []
```

Before checkout, validate product IDs against current catalog data and submit them to the backend for authoritative price and stock checks.

## Key takeaways

- Build the catalog around stable IDs, paginated remote data, and clear request states.
- Share cart state across routes and validate quantities.
- Use integer minor units for display calculations, but let the server calculate checkout totals.
- Handle responsive layout, missing data, slow networks, and stale products.

## References

- [Expo Router navigation](https://docs.expo.dev/router/basics/navigation/)
