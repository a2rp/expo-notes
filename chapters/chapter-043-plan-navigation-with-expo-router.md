# Chapter 043 - Plan Navigation with Expo Router

Navigation is the structure that lets people move through an app: home, profile, details, settings, or sign-in. Expo Router uses files and folders to define routes, then layouts describe how those routes are presented. A little planning prevents confusing back behavior and a route tree that mirrors the source folder without a clear user journey.

## 1. What is a route?

A route is a screen that can be opened through in-app navigation or, in many cases, a URL. In a file-based router, files in the app's route directory map to screens.

```text
app/
  index.tsx          -> /
  about.tsx          -> /about
  settings.tsx       -> /settings
  books/
    index.tsx        -> /books
    details.tsx      -> /books/details
```

The exact route directory depends on the project template; many projects use `app/` or `src/app/`. The special `_layout.tsx` file configures a navigator for the routes below it and is not itself a normal screen.

## 2. Routes are not the same as every component

Files placed directly in the route directory may become routes. Reusable cards, buttons, and helper functions usually belong outside that directory:

```text
src/
  app/                  # Screens and route layouts
    index.tsx
    books/
      index.tsx
      [bookId].tsx
  components/           # Reusable interface pieces
  features/              # Feature-specific logic and UI
  services/              # Data access helpers
```

This keeps navigation screens clear and avoids accidentally creating a route for a reusable component.

## 3. Choose a navigation structure by user task

Before creating files, list the main destinations and how users move between them. For example, a reading app might have:

```text
Home
├── Book details
│   └── Reading session
├── Search results
└── Settings
```

Then decide which destinations are top-level, which should stack on top of another screen, and which need tabs. Use a stack for a sequence of pages with back navigation. Use tabs for a small number of main, peer destinations that users switch between often. A drawer can hold secondary sections when a tab bar would be crowded.

Do not add tabs for every screen. Details and edit pages usually belong within a stack rather than taking a permanent top-level tab.

## 4. Understand layouts

A layout file defines how child routes are presented. Expo Router commonly uses `Stack`, `Tabs`, or `Drawer` navigators:

```text
app/
  _layout.tsx       # Root layout, often a stack
  index.tsx
  settings.tsx
```

A root stack can give the app a navigation history. A nested folder can have its own `_layout.tsx` when those routes share a navigator or screen options. Avoid nesting navigators without a user-flow reason; every nested navigator adds behavior to understand.

## 5. Use route groups for organization

Parentheses in a directory name can group routes without adding that name to the URL:

```text
app/
  (tabs)/
    _layout.tsx
    index.tsx
    search.tsx
```

The group can organize and configure a set of routes while routes remain at their intended URL paths. A group name is for the router's organization; it is not necessarily a visible screen or path segment.

## 6. Plan navigation and route names

Choose names that describe destinations and stay stable. For example:

```text
app/
  index.tsx
  books/
    index.tsx
    [bookId].tsx
  account/
    settings.tsx
```

Use the route structure to represent the app's navigation. Avoid names like `screen1.tsx` or `page-final-new.tsx`. A route file should render a screen; move repeated visual pieces into components.

## 7. Links versus imperative navigation

For a visible navigation link, `Link` is declarative and makes the destination clear in the component tree. For navigation triggered by a completed action, such as saving a form, `useRouter` can navigate in the event handler. The upcoming navigation chapters show concrete examples.

Conceptually:

```tsx
<Link href="/settings">Settings</Link>
```

or after an action:

```tsx
router.navigate("/books");
```

Use the same route path consistently and keep a sensible back path.

## 8. Support URLs and deep links from the beginning

Expo Router gives route paths meaning beyond an in-app button. A route may be opened from a shared URL, notification, or external link. That means a screen should not assume the user always arrived from one particular previous screen. Handle missing data and invalid route parameters gracefully.

For example, a book detail route should be able to load a book from its ID even if the app opened directly on that URL.

## 9. Sketch back behavior

For each screen, ask:

- Is there a previous screen in the stack?
- Should this screen show a back button?
- What happens if the app opens this route directly?
- After saving or canceling, where should the user go?
- Should closing this screen discard unsaved changes?

Back behavior should follow the user's path without trapping them or sending them to an unrelated screen.

## 10. Common planning mistakes

- Treating every component file as a route.
- Adding many nested navigators with no clear purpose.
- Using tabs for temporary detail or editing screens.
- Assuming a route can only open from its parent screen.
- Choosing unstable route names that expose internal implementation details.
- Forgetting loading, not-found, sign-in, or error states for direct route entry.
- Designing navigation before listing the main user tasks.

## Exercises with answers

### Exercise 1

In a file-based router, what does a route file represent?

**Answer:** A screen that can be navigated to by its route path. Reusable components should usually live outside the route directory.

### Exercise 2

Which is a better fit for switching among Home, Search, and Library: a stack or tabs?

**Answer:** Tabs are a good fit because these are peer, top-level destinations users may switch between often.

### Exercise 3

Should a reusable `BookCard.tsx` usually be a route?

**Answer:** No. It is a reusable component and should usually live in a components or feature folder outside the route directory.

### Exercise 4

Why should a detail screen handle being opened directly by URL?

**Answer:** Users may arrive from a shared link or external event rather than navigating from the expected parent screen. The route should load or report missing data safely.

## Coding challenge: plan a small library route tree

Design a route folder structure for an app with Home, Search, Book Details, and Settings. Home, Search, and Settings should be tabs. Book Details should open above the tabs in a stack. Show the file tree and explain the paths conceptually.

### Solution

```text
app/
  _layout.tsx                 # Root stack
  (tabs)/
    _layout.tsx               # Tab navigator
    index.tsx                  # Home tab
    search.tsx                 # Search tab
    settings.tsx               # Settings tab
  books/
    [bookId].tsx               # Book detail route
```

The tabs are peer destinations. The dynamic `bookId` route represents a particular book. A link or router action can open the detail route above the tab experience. Reusable `BookCard` and `SearchField` components belong in a separate `components/` or `features/` folder.

## Key takeaways

- Plan routes around the user's destinations and tasks.
- In Expo Router, route files live in the app directory and layouts configure navigation.
- Use stacks for drill-down flows and tabs for a small set of peer destinations.
- Keep reusable components outside the route directory.
- Design routes to handle direct entry, missing data, and sensible back behavior.

## References

- [Expo Router introduction](https://docs.expo.dev/router/introduction/)
