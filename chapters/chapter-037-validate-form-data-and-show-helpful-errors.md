# Chapter 037 - Validate Form Data and Show Helpful Errors

Validation checks whether entered data is usable before an app acts on it. Good validation helps the user fix a specific field. It does not replace validation on a server: client-side checks improve the experience, while trusted systems must still verify incoming data.

## 1. Validate what the app actually needs

Start with clear rules. For example, a contact form might require a name, an email-shaped value, and a message. Avoid rules that are stricter than the actual product needs.

```ts
type Values = { name: string; email: string };
type Errors = Partial<Record<keyof Values, string>>;

function validate(values: Values): Errors {
  const errors: Errors = {};
  if (!values.name.trim()) errors.name = "Enter your name.";
  if (!values.email.trim()) errors.email = "Enter your email address.";
  return errors;
}
```

`trim()` removes whitespace at the start and end. This way, a string containing only spaces does not count as a meaningful name.

## 2. Keep validation separate from display

A validation function receives values and returns errors. It does not need to know how a screen looks:

```ts
const errors = validate({ name: "   ", email: "sam@example.test" });
// errors.name is "Enter your name."
```

Keeping rules separate makes them easier to test, reuse, and update. UI components decide when to display returned errors.

## 3. Validate at a helpful time

Showing errors on every keystroke can be distracting. Common approaches include:

- Validate after the user leaves a field (blur).
- Validate after the first submit attempt.
- After the first submit attempt, update errors as the user corrects fields.

Choose an approach that helps the user notice problems without interrupting typing. Keep an error close to the field it describes.

## 4. Show specific, accessible messages

Prefer “Enter your email address” over “Invalid input.” The error should describe the action the user can take. Mark the field as invalid where supported and render a text message rather than relying only on a red border.

```tsx
<TextInput
  accessibilityLabel="Email address"
  accessibilityHint={emailError ?? "Enter an address where we can contact you."}
  value={email}
  onChangeText={setEmail}
  accessibilityState={{ invalid: Boolean(emailError) }}
/>
{emailError ? <Text accessibilityRole="alert">{emailError}</Text> : null}
```

Accessibility props and how they are announced can vary by platform. Test the form with a screen reader, and do not announce a rapidly changing error on every character.

## 5. Example: validate a simple email field

A basic shape check can catch obvious mistakes, but email formats have edge cases. Do not treat a regular expression as proof that an address exists. For accounts, confirmation or server-side verification is needed.

```ts
function looksLikeEmail(value: string) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value.trim());
}
```

Then report a practical message:

```ts
if (!values.email.trim()) {
  errors.email = "Enter your email address.";
} else if (!looksLikeEmail(values.email)) {
  errors.email = "Check the email format, such as name@example.test.";
}
```

The `.test` call returns `true` or `false`. The example is deliberately a simple typo check, not a complete email standard implementation.

## 6. Validate on submit

The submit handler should validate the current values, show errors if any exist, and only continue when the form is valid:

```tsx
function handleSubmit() {
  const nextErrors = validate(values);
  setErrors(nextErrors);

  if (Object.keys(nextErrors).length > 0) return;

  // Send the valid values to the next step.
}
```

The server must still validate data received from the app. A modified client can bypass its own checks.

## 7. Handle server errors separately

Some problems can only be discovered after a request, such as an email already being registered. Keep network/server errors distinct from field format errors, and show a message the user can act on. Clear or update an error when a new request succeeds.

```tsx
try {
  await createAccount(values);
  setFormError("");
} catch {
  setFormError("We could not create the account. Check your details and try again.");
}
```

Never display raw stack traces or private server details to the user.

## 8. Avoid common validation mistakes

- Showing a generic error that does not say what to fix.
- Validating only on the client and trusting client-submitted data on the server.
- Rejecting valid names or email addresses with overly strict rules.
- Showing errors before the user has a fair chance to type.
- Using color without explanatory text.
- Clearing every error after any one field changes.
- Logging passwords, authentication codes, or personal form contents.

## Exercises with answers

### Exercise 1

What does `trim()` help detect in a required text field?

**Answer:** It removes leading and trailing whitespace so an input made only of spaces can be treated as empty.

### Exercise 2

Does a basic email regular expression prove an address exists?

**Answer:** No. It can catch common formatting mistakes, but only a confirmation flow can establish that the user can receive mail at that address.

### Exercise 3

Why validate on the server even when the app validates before submitting?

**Answer:** A client can be modified or bypassed. The server must treat incoming data as untrusted and enforce its own rules.

### Exercise 4

Which is more helpful: “Invalid” or “Enter your name” for a missing required name?

**Answer:** “Enter your name” is more specific and tells the user how to fix the field.

## Coding challenge: validate a sign-up form

Create a validation function for a name, email, and password. Require a non-empty name, a simple email shape, and a password of at least eight characters. Return field-specific messages and solve the function.

### Solution

```ts
type SignUpValues = { name: string; email: string; password: string };
type SignUpErrors = Partial<Record<keyof SignUpValues, string>>;

function validateSignUp(values: SignUpValues): SignUpErrors {
  const errors: SignUpErrors = {};

  if (!values.name.trim()) {
    errors.name = "Enter your name.";
  }

  const email = values.email.trim();
  if (!email) {
    errors.email = "Enter your email address.";
  } else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
    errors.email = "Check the email address format.";
  }

  if (values.password.length < 8) {
    errors.password = "Use at least 8 characters for the password.";
  }

  return errors;
}
```

Example:

```ts
const errors = validateSignUp({ name: "  ", email: "sam@", password: "abc" });
// name: Enter your name.
// email: Check the email address format.
// password: Use at least 8 characters for the password.
```

In a real form, show these errors at an appropriate time and validate again on the server before creating an account. Password rules must match the service's actual requirements and should not be needlessly restrictive.

## Key takeaways

- Write clear, testable rules and keep validation separate from the UI.
- Display specific messages near the fields they describe.
- Choose a validation timing that helps without disrupting typing.
- Treat client-side checks as a usability aid, not a security boundary.
- Handle server errors, protect private values, and test accessibility announcements.

## References

- [React Native TextInput](https://reactnative.dev/docs/textinput)
