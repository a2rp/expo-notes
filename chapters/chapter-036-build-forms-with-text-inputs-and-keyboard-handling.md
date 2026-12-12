# Chapter 036 - Build Forms with Text Inputs and Keyboard Handling

Forms let people enter information such as a name, email address, password, or search query. A reliable form gives each field a clear label, uses an appropriate keyboard, keeps the input value in state, and makes sure the keyboard does not hide the field being edited.

## 1. A controlled TextInput

In a controlled input, React state stores the current text. `value` displays it and `onChangeText` updates it:

```tsx
import { useState } from "react";
import { TextInput, View } from "react-native";

export function SearchField() {
  const [query, setQuery] = useState("");

  return (
    <View>
      <TextInput
        value={query}
        onChangeText={setQuery}
        placeholder="Search books"
        accessibilityLabel="Search books"
        returnKeyType="search"
      />
    </View>
  );
}
```

When the user types, `onChangeText` receives the new string. The component updates state, then renders the new value. This lets your app validate, clear, submit, or otherwise use the input.

## 2. Use appropriate input options

Choose keyboard and text behavior that fits the value:

```tsx
<TextInput
  value={email}
  onChangeText={setEmail}
  keyboardType="email-address"
  autoCapitalize="none"
  autoCorrect={false}
  textContentType="emailAddress"
  placeholder="name@example.test"
  accessibilityLabel="Email address"
/>
```

The placeholder is only an example of a format. It is not a substitute for a persistent label. Useful options include:

- `keyboardType`: suggest a keyboard such as email or numeric.
- `autoCapitalize`: control automatic capitalization.
- `autoCorrect`: turn text correction on or off where appropriate.
- `secureTextEntry`: hide sensitive typed text such as a password.
- `returnKeyType`: describe the keyboard action key.
- `multiline`: allow longer text over multiple lines.

Available options and behavior can differ by platform. Test on the operating systems you support.

## 3. Always provide a clear label

Keep a visible label near each field:

```tsx
<View>
  <Text nativeID="email-label">Email address</Text>
  <TextInput
    accessibilityLabel="Email address"
    value={email}
    onChangeText={setEmail}
    keyboardType="email-address"
  />
</View>
```

The visible label helps everyone remember what the value means after typing begins. A placeholder disappears as the user types, so it should provide a short hint, not carry the only label.

## 4. Keep related fields in state

For a small form, separate state variables are simple:

```tsx
const [name, setName] = useState("");
const [email, setEmail] = useState("");
```

For several fields that update together, use one object:

```tsx
const [form, setForm] = useState({ name: "", email: "" });

function updateName(name: string) {
  setForm((current) => ({ ...current, name }));
}
```

Spread the previous object so changing one value does not erase the others. For a larger multi-step form, a reducer or form library may be easier to maintain.

## 5. Handle the software keyboard

When the keyboard opens, it can cover fields near the bottom of the screen. `KeyboardAvoidingView` can adjust layout; behavior differs by platform, so test and tune it:

```tsx
import { KeyboardAvoidingView, Platform, ScrollView } from "react-native";

<KeyboardAvoidingView
  style={{ flex: 1 }}
  behavior={Platform.OS === "ios" ? "padding" : undefined}
>
  <ScrollView contentContainerStyle={{ padding: 16 }} keyboardShouldPersistTaps="handled">
    {/* input fields and buttons */}
  </ScrollView>
</KeyboardAvoidingView>
```

`keyboardShouldPersistTaps="handled"` allows handled taps on children such as a submit button without first dismissing the keyboard. It does not replace good scrolling or keyboard layout testing.

## 6. Move between fields

Give the keyboard a helpful return key and focus the next field when appropriate:

```tsx
const emailRef = useRef<TextInput>(null);

<TextInput
  value={name}
  onChangeText={setName}
  returnKeyType="next"
  onSubmitEditing={() => emailRef.current?.focus()}
/>

<TextInput ref={emailRef} value={email} onChangeText={setEmail} />
```

Import `useRef` from React and `TextInput` from React Native. Avoid forcing users through a fixed focus order when the form has conditional fields.

## 7. Multiline input

For a description or message, use `multiline` and give the field room to grow or scroll:

```tsx
<TextInput
  value={message}
  onChangeText={setMessage}
  multiline
  numberOfLines={5}
  textAlignVertical="top"
  placeholder="Write a message"
  accessibilityLabel="Message"
/>
```

The exact effect of `numberOfLines` can vary by platform. Set a useful minimum height and test long text.

## 8. Avoid common input problems

- Treating a placeholder as the field's only label.
- Using `keyboardType="numeric"` for a value that can include symbols or leading zeroes, such as a postal code.
- Storing a number directly while a user is typing it. A string can represent an incomplete value like `""` or `"1."`.
- Forgetting to preserve other fields when updating a form object.
- Letting the keyboard cover the active input or submit button.
- Printing passwords or personal input into logs.
- Assuming keyboard props behave identically across platforms.

## Worked example: contact form state

```tsx
const [form, setForm] = useState({ name: "", email: "", message: "" });

function updateField(field: keyof typeof form, value: string) {
  setForm((current) => ({ ...current, [field]: value }));
}
```

Use it with fields:

```tsx
<TextInput value={form.name} onChangeText={(value) => updateField("name", value)} />
<TextInput value={form.email} onChangeText={(value) => updateField("email", value)} keyboardType="email-address" />
<TextInput value={form.message} onChangeText={(value) => updateField("message", value)} multiline />
```

In the screen, add visible labels, styles, and a scroll/keyboard strategy around these controls.

## Exercises with answers

### Exercise 1

What connects a controlled input to React state?

**Answer:** The `value` prop reads the state, and `onChangeText` updates the state when the text changes.

### Exercise 2

Should the email field normally capitalize the first letter automatically?

**Answer:** No. Set `autoCapitalize="none"` for an email address and generally disable autocorrection.

### Exercise 3

Why should a placeholder not replace a visible label?

**Answer:** It disappears after typing and does not provide a persistent description of the field.

### Exercise 4

Why may a string be better than a number while editing a numeric-looking value?

**Answer:** A user may temporarily enter an empty value, a decimal point, or leading zeros. A string preserves the exact intermediate text until validation or conversion.

## Coding challenge: build a contact form shell

Create a component with name, email, and message fields. Keep all three values in one typed state object, use a suitable email keyboard, make the message multiline, and show a submit button that is enabled only when every field has non-whitespace text. Include the solution.

### Solution

```tsx
import { useState } from "react";
import { Pressable, StyleSheet, Text, TextInput, View } from "react-native";

type ContactFormValues = { name: string; email: string; message: string };

export function ContactForm() {
  const [form, setForm] = useState<ContactFormValues>({ name: "", email: "", message: "" });

  function updateField(field: keyof ContactFormValues, value: string) {
    setForm((current) => ({ ...current, [field]: value }));
  }

  const canSubmit = Object.values(form).every((value) => value.trim().length > 0);

  return (
    <View style={styles.form}>
      <Text>Name</Text>
      <TextInput value={form.name} onChangeText={(value) => updateField("name", value)} style={styles.input} />

      <Text>Email address</Text>
      <TextInput
        value={form.email}
        onChangeText={(value) => updateField("email", value)}
        keyboardType="email-address"
        autoCapitalize="none"
        autoCorrect={false}
        style={styles.input}
      />

      <Text>Message</Text>
      <TextInput
        value={form.message}
        onChangeText={(value) => updateField("message", value)}
        multiline
        textAlignVertical="top"
        style={[styles.input, styles.message]}
      />

      <Pressable disabled={!canSubmit} accessibilityRole="button" style={[styles.button, !canSubmit && styles.disabled]} onPress={() => console.log("Submit form")}>
        <Text style={styles.buttonText}>Send message</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  form: { padding: 16, gap: 8 },
  input: { minHeight: 46, borderWidth: 1, borderColor: "#94a3b8", borderRadius: 8, padding: 12 },
  message: { minHeight: 120 },
  button: { minHeight: 48, alignItems: "center", justifyContent: "center", backgroundColor: "#1d4ed8", borderRadius: 8, marginTop: 8 },
  disabled: { backgroundColor: "#94a3b8" },
  buttonText: { color: "white", fontWeight: "700" },
});
```

The button is only a form shell: replace the `console.log` with a submission function, add validation messages, and place the form inside a keyboard-aware scroll layout for a complete screen. Never log sensitive user-entered data.

## Key takeaways

- Controlled inputs keep typed text synchronized with React state.
- Use appropriate keyboard and capitalization settings for each field.
- Provide persistent labels and handle keyboard overlap on real devices.
- Keep input as text while the user edits, then validate and convert deliberately.
- Avoid logging private field values and test platform-specific keyboard behavior.

## References

- [React Native TextInput](https://reactnative.dev/docs/textinput)
