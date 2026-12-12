# Chapter 067 - Manage Forms and User Input Across Screens

Forms collect information such as a profile, search query, or sign-up request. A reliable form keeps field values in state, explains validation errors, prevents duplicate submissions, and preserves a draft when the user moves between screens if that is part of the experience.

## 1. Controlled text inputs

In a controlled input, React state is the current value:

```tsx
const [name, setName] = useState('');

<TextInput
  value={name}
  onChangeText={setName}
  placeholder="Your name"
  autoCapitalize="words"
  returnKeyType="next"
/>
```

For email, use `keyboardType="email-address"` and `autoCapitalize="none"`. A keyboard hint improves typing but does not validate the value.

## 2. Validate fields

Validate when submitting or after a field has been visited. Keep error text specific and close to the field.

```tsx
function validateEmail(value: string): string | null {
  const email = value.trim();
  if (!email) return 'Enter an email address.';
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return 'Enter a valid email address.';
  return null;
}
```

Client validation helps the user, but the server must validate again. Avoid claiming that a simple pattern proves an email account exists.

## 3. Submit safely

```tsx
const [submitting, setSubmitting] = useState(false);
const [error, setError] = useState<string | null>(null);

async function submit() {
  const emailError = validateEmail(email);
  if (emailError) { setError(emailError); return; }
  if (submitting) return;

  setSubmitting(true);
  setError(null);
  try {
    await saveProfile({ email: email.trim() });
    navigation.replace('ProfileComplete');
  } catch {
    setError('Could not save your details. Try again.');
  } finally {
    setSubmitting(false);
  }
}
```

Disable the button while submission is in progress. For an operation where duplicates matter, the server should also support safe duplicate handling.

## 4. Build a multi-field form

```tsx
type ProfileForm = { name: string; email: string; bio: string };
const [form, setForm] = useState<ProfileForm>({ name: '', email: '', bio: '' });

function updateField<K extends keyof ProfileForm>(key: K, value: ProfileForm[K]) {
  setForm((current) => ({ ...current, [key]: value }));
}
```

Example use:

```tsx
<TextInput value={form.name} onChangeText={(value) => updateField('name', value)} />
<TextInput value={form.email} onChangeText={(value) => updateField('email', value)} keyboardType="email-address" />
<TextInput value={form.bio} onChangeText={(value) => updateField('bio', value)} multiline maxLength={160} />
```

Avoid mutating the existing `form` object. Return a new object so React can detect the update.

## 5. Preserve drafts across screens

For a short multi-screen wizard, place draft state in a parent or context that remains mounted across the steps. If drafts should survive app restart, persist them locally and clear them after successful completion or explicit cancellation.

```tsx
type SignupDraft = { name: string; email: string };
const SignupDraftContext = createContext<{
  draft: SignupDraft;
  update: (next: Partial<SignupDraft>) => void;
} | null>(null);
```

The provider can wrap the route group; each step reads and updates the shared draft. For larger forms, a dedicated form-state library may reduce repetitive validation and field wiring.

## 6. Keyboard and accessibility details

- Put form content in a scrollable layout so fields remain reachable when the keyboard opens.
- Use clear labels; a placeholder alone disappears while typing and is not a complete label.
- Set `accessibilityLabel` or associate visible labels with inputs.
- Show validation errors in text and ensure they are announced or discoverable.
- Move focus to the next field when appropriate and offer a clear submit action.
- Avoid placing a submit button under the keyboard without a way to reach it.

## 7. Avoid common form problems

- Never store passwords in ordinary draft storage.
- Do not erase all fields when one validation rule fails.
- Do not show a success state until the save operation succeeds.
- Preserve input after a network error so the person does not retype it.
- Normalize values consistently, for example trimming leading/trailing email spaces.
- Treat server validation errors as part of the form and map them to useful messages.

## Exercises with answers

### Exercise 1

**Question:** Why keep a text input's value in React state?

**Answer:** State is the current source of truth, so validation, submit payloads, and screen rendering use the latest value.

### Exercise 2

**Question:** Should the form clear after a failed request?

**Answer:** Usually no. Preserve the values so the user can retry without retyping.

### Exercise 3

**Question:** Does setting the email keyboard type validate an email?

**Answer:** No. It only suggests a keyboard layout; validate client-side and on the server.

### Exercise 4

**Question:** How can a three-step form retain values while moving between screens?

**Answer:** Keep the draft in a mounted parent or context, and persist it only if it must survive a restart.

## Coding challenge: validate a simple profile

**Task:** Require a non-empty trimmed name and valid email; return all errors together.

**Solved answer:**

```tsx
type ProfileErrors = { name?: string; email?: string };

function validateProfile(input: { name: string; email: string }): ProfileErrors {
  const errors: ProfileErrors = {};
  if (!input.name.trim()) errors.name = 'Name is required.';
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(input.email.trim())) {
    errors.email = 'Enter a valid email address.';
  }
  return errors;
}

const errors = validateProfile({ name: '  Mira  ', email: 'mira@example.test' });
// errors is {} because the trimmed name and email are valid for this check.
```

This is basic client-side validation for feedback. The backend must perform its own checks and remain authoritative.

## Key takeaways

- Use controlled inputs and one clear source of truth for form values.
- Validate without discarding the user's input; explain errors beside fields.
- Prevent duplicate submits and handle server errors gracefully.
- Keep multi-screen drafts in a shared owner and persist only when needed.
- Plan for keyboard behavior, labels, focus, and accessibility from the start.

## References

- [React Native TextInput](https://reactnative.dev/docs/textinput)
