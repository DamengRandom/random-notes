# Code Review

## Some personal thoughts

Ask some questions about the PR when we are reviewing the code:

- Finding and introducing the coding conventions and standard, so team could follow together (write some code style guide document for the team), (eg: Defined type `any` inside TypeScript codebase)

- Think from infrastructure level, is the code going to break agreed structure of existing codebase or would be harder to be maintained later on? (eg: Higher level maintainence of the existing codebase)

- Think about whether the code is going to break the related code logic — for example, if we add a try/catch block in one of the sub-functions called `trackingCheckout` (which is used for tracking checkout functionality as one of the observability functionalities) and that sub-function belongs to the checkout functionality. If we catch the error in this function, it will block the entire checkout functionality, meaning the user will not be able to finish the checkout process because the observability function failed. The observability sub-function failing should not block the checkout functionality, right?

- Is the code satisfy with the business requirements? Or is it just a technical solution? [Don't forget to check the JIRA/Linear/Task related ticket descriptions and understand the business requirements]

- Is the code improved the tech debts or bring more to the existing codebase? (Eg: hardcode, same logic duplicated, too large functionality file created and etc ...)

- When reading code, please ask ourselves a question: is this code easier to understand? (When I write code, does next Engineer easier to capture the code logics with effective comments?)

- Is the code is wrong? (eg: code logic is not able to achieve the expected result and etc ...)

- Check the `unhappy paths`: empty, null, duplicate, timeout, concurrent, and partially failed, ensure both positive & negative path has been covered when doing coding development ~

- Is the code exposed some secrets, volunerabilities etc ...? (`Security` considerations)

- Check rollout and rollback. Can old and new versions run together during the deployment? Are migrations `backward compatible`?

- Please be very careful for the small and straight changes (We definitely are needed to think borader or wider when reviewing the small changes, sometimes, small changes could cause bigger issues)

- Is the code easy to be tested? (Unit test, integration test, etc ...) [Break the unit tests !!]

- When giving feedbacks, try to be more specific, and give some examples with a polite tone

- When receiving feedbacks, try to be more polite and ask constructive questions based on comments if certain parts are not clear

- Divide approval for 3 stages:

  - 1st stage: Merge blocker - the code better not merged into the `main/master/develop` branch

  - 2nd stage: To discuss - for the code we are not sure about, need to dive more

  - 3rd stage: Minor - Nit, optional, not important

- Better to have peer review for the PR, so we can get more feedbacks from the team before merge (slow down the merge process, specially when reviewing the PRs which are quite essential or with previous tech debts, or bugfixes and so on)

- If the code is very important, we can try to set break points to check the code logic and the data flow (eg: use `debugger` statement in the code)

- Last but not least, lets always encourage team members in order to bring more positive energy to the team ~

## Focus on TypeScript / JavaScript

- Keep `strict: true`. Also consider `noUncheckedIndexedAccess`, which catches `arr[0]` being undefined.

- No `any`. Use `unknown` and narrow it.

- Validate external data at runtime. Types vanish at compile time, so `as User` checks nothing.

```ts
const user = (await res.json()) as User;       // bad
const user = UserSchema.parse(await res.json()); // good (e.g. Zod)
```

- Better use const instead of enum, reference [doc](https://www.typescriptlang.org/docs/handbook/enums.html#objects-vs-enums)

- Challenge every `as`, `!`, and `@ts-ignore`. Prefer narrowing or satisfies. If suppression is unavoidable, use `@ts-expect-error` with a reason.

- Use `??` for defaults, not `||`, when `0`, `""`, or `false` are valid. Use `===`.

- Handle every `union` case. Use a `never` check in `default`, so new variants cause compile errors.

## Focus on NodeJS

- Don't swallow errors. Handle them or rethrow with `new Error("...", { cause: err })`. Don't leak stack traces to clients.

- Protect secrets. Keep them out of code, logs, and error messages. Validate required env vars at startup.

## Focus on NextJS

> Examples assume the App Router on Next.js 15 / 16. Helpers such as `requireUser()`, `getProducts()`, `logger` and `db` stand in for your own code.

### Merge blocker: security and data

- Server Actions must authenticate, authorize and validate. They can be called directly with a POST request, even if the button is hidden. Route Handlers need the same checks.

```tsx
// ❌ Bad: anyone can delete any post
"use server";
export async function deletePost(id: string) {
  await db.post.delete({ where: { id } });
}
```

```tsx
// ✅ Good
"use server";
export async function deletePost(input: unknown) {
  const user = await requireUser(); // authenticate
  const id = z.string().min(1).parse(input); // validate
  const post = await db.post.findUnique({ where: { id } });
  if (!post || post.authorId !== user.id) throw new Error("Not found"); // authorize
  await db.post.delete({ where: { id } });
  revalidatePath("/posts");
}
```

> 💬 This action is a public endpoint. Please check the session, ownership, and input inside it.

- Check auth where data is accessed. Middleware (`proxy.ts` in Next.js 16) is useful for redirects, but shouldn't be the only protection. Layouts aren't enough either, since they don't re-render on every navigation.

```tsx
// ❌ Bad: assumes middleware or the layout already checked
const invoice = await db.invoice.findUnique({ where: { id } });
```

```tsx
// ✅ Good: the query itself enforces access
const user = await requireUser();
const invoice = await db.invoice.findFirst({ where: { id, ownerId: user.id } });
if (!invoice) notFound();
```

> 💬 A logged-in user could change the ID and see another customer's invoice. Please scope the query to the user.

- Send only required fields to Client Components. Their props are serialized to the browser, even if never displayed.

```tsx
// ❌ Bad: may expose passwordHash, email, internal flags
<Profile user={user} />
```

```tsx
// ✅ Good
<Profile user={{ name: user.name, avatarUrl: user.avatarUrl }} />
```

> 💬 `Profile` is a Client Component, so the full DB row reaches the browser. Can we pass only the fields it uses?

- Keep secrets on the server. `NEXT_PUBLIC_` values are public.

```ts
// ❌ Bad: inlined into the browser bundle
const key = process.env.NEXT_PUBLIC_STRIPE_SECRET_KEY;
```

```ts
// ✅ Good: the build fails if a Client Component imports this file
import "server-only";
const key = process.env.STRIPE_SECRET_KEY;
```

> 💬 `NEXT_PUBLIC_` values are public. Please rename this, move it server-side, and rotate the key if it was ever deployed.

- Never share user-specific cached data.

```ts
// ❌ Bad: every user shares the key "orders"
const getOrders = (userId: string) =>
  unstable_cache(() => db.order.findMany({ where: { userId } }), ["orders"])();
```

```ts
// ✅ Good: deduplicated within one request, not shared between users
import { cache } from "react";
const getOrders = cache((userId: string) =>
  db.order.findMany({ where: { userId } })
);
```

> 💬 The cache key omits `userId`, so one user could receive another's orders.

### Correctness: block when it is a confirmed bug

- Refresh cached data after a mutation. For tagged data, Next.js 16 offers `updateTag("products")` in Server Actions when users must see their change immediately.

```ts
// ❌ Bad: the page may keep showing the old name
await db.product.update({ where: { id }, data: { name } });
```

```ts
// ✅ Good
await db.product.update({ where: { id }, data: { name } });
revalidatePath(`/products/${id}`);
```

> 💬 Which cached pages show this data? I don't see them being invalidated.

- Don't call `redirect()` inside `try/catch`. `redirect()` and `notFound()` work by throwing, so `catch` intercepts them.

```ts
// ❌ Bad: a successful save returns "Failed"
try {
  await savePost(data);
  redirect("/posts");
} catch {
  return { error: "Failed" };
}
```

```ts
// ✅ Good
try {
  await savePost(data);
} catch (err) {
  logger.error(err);
  return { error: "Failed" };
}
redirect("/posts");
```

> 💬 `redirect()` throws internally, so this `catch` will swallow it. Please move it after the block.

- Await request APIs. `params`, `searchParams`, `cookies()` and `headers()` are async, and synchronous access was removed in Next.js 16.

```tsx
// ❌ Bad
export default function Page({ params }: { params: { id: string } }) {
  return <Product id={params.id} />;
}
```

```tsx
// ✅ Good
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  return <Product id={id} />;
}
```

> 💬 `params` is a Promise in our Next.js version. Please type it that way and await it.

- Avoid hydration mismatches. The first client render must match the server HTML. Also look for `Date.now()`, `Math.random()` and locale-dependent dates during render.

```tsx
// ❌ Bad: the server has no localStorage
const [theme] = useState(
  typeof window === "undefined" ? "light" : localStorage.getItem("theme")
);
```

```tsx
// ✅ Good: read a cookie on the server and pass it down
const theme = (await cookies()).get("theme")?.value ?? "light";
return <ThemeProvider initialTheme={theme}>{children}</ThemeProvider>;
```

> 💬 The server and browser can render different values here, causing a hydration error.

### To discuss / Minor: performance and design

- Keep `"use client"` low in the tree, because everything that file imports joins the client bundle.

```tsx
// ❌ Bad: the whole page becomes client code for one button
"use client";
export default function ProductPage() { /* ...everything... */ }
```

```tsx
// ✅ Good: only LikeButton.tsx has "use client"
export default async function ProductPage() {
  const product = await getProduct();
  return (
    <>
      <ProductDetails product={product} />
      <LikeButton productId={product.id} />
    </>
  );
}
```

> 💬 Only the button needs interactivity. Can we move `"use client"` there?

- Fetch initial data in Server Components, and call the shared function directly instead of your own `/api` route. Client fetching is fine for polling or live search, ideally with SWR or TanStack Query.

```tsx
// ❌ Bad: extra round trip, manual loading, no error handling
"use client";
useEffect(() => {
  fetch("/api/products").then((r) => r.json()).then(setProducts);
}, []);
```

```tsx
// ✅ Good
export default async function Page() {
  const products = await getProducts();
  return <ProductList products={products} />;
}
```

> 💬 This is initial page data. Can we load it in the Server Component and drop the effect?

- Avoid request waterfalls.

```ts
// ❌ Bad: total time = user + products + reviews
const user = await getUser();
const products = await getProducts();
const reviews = await getReviews();
```

```ts
// ✅ Good: total time = the slowest one
const [user, products, reviews] = await Promise.all([
  getUser(),
  getProducts(),
  getReviews(),
]);
```

> 💬 These calls look independent. Can we run them in parallel?

- Don't let one slow section block the page.

```tsx
// ❌ Bad: nothing below renders until this finishes
const recommendations = await getSlowRecommendations();
```

```tsx
// ✅ Good: the component fetches its own data and streams in
<ProductDetails product={product} />
<Suspense fallback={<RecommendationsSkeleton />}>
  <Recommendations />
</Suspense>
```

> 💬 Recommendations aren't critical content. Can we stream them with `Suspense`?

- Don't use effects for derived values.

```tsx
// ❌ Bad: extra render, and state can get out of sync
const [total, setTotal] = useState(0);
useEffect(() => setTotal(items.reduce((s, i) => s + i.price, 0)), [items]);
```

```tsx
// ✅ Good
const total = items.reduce((s, i) => s + i.price, 0);
```

> 💬 `total` can be calculated during render, so we don't need the state or effect.

### Quick PR scan

| If you see... | Ask... |
| --- | --- |
| `"use server"` or `route.ts` | Are auth, ownership and validation inside? |
| `"use client"` | Can it move lower? What props cross over? |
| `NEXT_PUBLIC_` | Is it safe for everyone to see? |
| `"use cache"`, `unstable_cache`, `revalidate` | Is it user-specific? What invalidates it? |
| `useEffect` | Is it syncing with something external, or is it unnecessary? |
| Several `await`s in a row | Are they independent? |
| `try/catch` | Does it contain `redirect()` or `notFound()`? |
| A new page | Are loading, error, empty and not-found states handled? |
| `<img>` or `<a href="/...">` | Should it be `next/image` or `next/link`? |


Above are my code review thoughts (will keep updated based on daily working experience), welcome to give me more feedbacks ~ Thanks for reading ~
