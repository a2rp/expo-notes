# Chapter 053 - Configure URL Schemes and App Links

This chapter turns the linking ideas from the previous chapter into configuration. A custom scheme lets an address such as `readerapp://books/42` open your app. Android App Links and iOS Universal Links let a verified HTTPS address open the app. The app and the website must agree about which paths belong to which application.

## 1. Give the app stable identifiers

Before linking, choose stable native identifiers:

```json
{
  "expo": {
    "scheme": "readerapp",
    "ios": {
      "bundleIdentifier": "com.example.reader"
    },
    "android": {
      "package": "com.example.reader"
    }
  }
}
```

These values are examples. Replace them with identifiers that belong to your app. Once the app is distributed, changing native identifiers can create a different app identity, so decide carefully.

## 2. Configure a custom URL scheme

The top-level `scheme` adds an app-specific URL scheme. With `readerapp`, the app can be opened with a URL such as:

```text
readerapp://books/42
```

Expo Router maps the path after the scheme to the route file. A scheme name should be distinctive. A custom scheme is not a verified domain, and another app could potentially register the same name.

After changing the scheme, create and install a new development or production build. The scheme is compiled into native app configuration; reloading JavaScript is not enough.

## 3. Configure Android App Links

Android uses an intent filter for the HTTPS domain and paths the app should handle. Add it to the `android` object:

```json
{
  "expo": {
    "android": {
      "package": "com.example.reader",
      "intentFilters": [
        {
          "action": "VIEW",
          "autoVerify": true,
          "category": ["BROWSABLE", "DEFAULT"],
          "data": [
            {
              "scheme": "https",
              "host": "reader.example.test",
              "pathPrefix": "/books"
            }
          ]
        }
      ]
    }
  }
}
```

Keep the `intentFilters` inside the existing Expo configuration. The example handles HTTPS paths beginning with `/books`. Configure only the hosts and paths your app actually supports. `autoVerify: true` asks Android to verify the domain association.

## 4. Host Android's association file

The website must host a JSON file at:

```text
/.well-known/assetlinks.json
```

Example structure:

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.reader",
      "sha256_cert_fingerprints": ["AA:BB:CC:DD:REPLACE_WITH_REAL_FINGERPRINT"]
    }
  }
]
```

Replace the package name and fingerprint with the values for the signed app users install. Development, internal, and store builds may use different signing certificates. The file must be valid JSON, served over HTTPS with an appropriate JSON content type, and available without a login page or redirect that prevents verification.

## 5. Configure iOS Universal Links

For iOS, add the associated domain under `ios.associatedDomains`. Do not include `https://` in the entitlement value:

```json
{
  "expo": {
    "ios": {
      "bundleIdentifier": "com.example.reader",
      "associatedDomains": ["applinks:reader.example.test"]
    }
  }
}
```

The `applinks:` prefix is required. Add each domain the app should handle. A domain entitlement must be included in the signed app, so rebuild and install the app after adding or changing it.

## 6. Host iOS's association file

The website must host an `apple-app-site-association` file at:

```text
/.well-known/apple-app-site-association
```

Example JSON for the Books paths:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["TEAMID.com.example.reader"],
        "components": [
          { "/": "/books/*" }
        ]
      }
    ]
  }
}
```

Replace `TEAMID` with your Apple Developer Team ID and use the exact bundle identifier from your app. The file must be valid JSON, use the exact expected file name without a `.json` suffix, and be served from your domain over HTTPS. The path rules must match the routes the app can handle.

## 7. Keep app config and website config aligned

These settings must agree:

| Android | iOS |
| --- | --- |
| `android.package` | `ios.bundleIdentifier` |
| Host and path in `android.intentFilters` | Host in `ios.associatedDomains` |
| Package and signing fingerprint in `assetlinks.json` | Team ID and bundle identifier in the association file |

If any identifier differs, the operating system may open the browser rather than the app. Treat app configuration and hosted association files as one release feature.

## 8. Build and test the native configuration

After configuration changes:

1. Inspect the resolved Expo configuration.
2. Create a development build that includes the new intent filter or entitlement.
3. Install the build on a device or simulator.
4. Verify both the website association file and the app identifiers.
5. Test a matching path and a path that should remain on the website.
6. Test with the app open, closed, and not installed.

For Android development testing, an `adb` command can ask the system to open a URL:

```sh
adb shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE -d "https://reader.example.test/books/42" com.example.reader
```

Use your own domain and package name. A command can launch an intent, but only successful domain verification establishes the preferred verified App Link behavior.

## 9. Keep route matching narrow

Do not claim every URL on a domain if the app only supports a few paths. A website may contain pages that should remain in the browser. Limit intent filters and association-file rules to supported routes, such as books, articles, or invitations.

Route matching only chooses the app. The destination screen still validates the record and checks access permissions.

## 10. Common setup failures

- The app config host differs from the website association file's host.
- `https://` is mistakenly included in an iOS associated-domain entry.
- The Android signing fingerprint belongs to a different build certificate.
- The Apple Team ID or bundle identifier is wrong.
- The association file has invalid JSON, an incorrect path, or a login redirect.
- The app was not rebuilt after changing native config.
- A broad path rule opens web-only routes in the app.
- The route opens but the app does not validate the incoming ID or permissions.

## Exercises with answers

### Exercise 1

Should the iOS value be `https://reader.example.test` or `applinks:reader.example.test`?

**Answer:** Use `applinks:reader.example.test`; the entitlement value does not include the HTTPS protocol.

### Exercise 2

What must Android's `assetlinks.json` match?

**Answer:** It must match the Android package name and the SHA-256 certificate fingerprint for the signed app build.

### Exercise 3

What should replace `TEAMID` in the iOS association file?

**Answer:** The app's Apple Developer Team ID, paired with the exact bundle identifier.

### Exercise 4

Why is a new native build needed after adding an associated domain?

**Answer:** The domain association is added to native entitlements/manifest configuration embedded in the app binary.

### Exercise 5

Should the app handle every path on its public website?

**Answer:** No. Match only routes the app supports; web-only pages should remain on the website.

## Coding challenge: configure a link to an article

An app uses the route `app/articles/[articleId].tsx` and domain `learn.example.test`. Configure Android to handle HTTPS paths under `/articles`, configure iOS to associate the domain, and show the association-file path for each platform. Use placeholders for the signing fingerprint and Apple Team ID.

### Solution

App config:

```json
{
  "expo": {
    "scheme": "readerapp",
    "ios": {
      "bundleIdentifier": "com.example.reader",
      "associatedDomains": ["applinks:learn.example.test"]
    },
    "android": {
      "package": "com.example.reader",
      "intentFilters": [
        {
          "action": "VIEW",
          "autoVerify": true,
          "category": ["BROWSABLE", "DEFAULT"],
          "data": [
            { "scheme": "https", "host": "learn.example.test", "pathPrefix": "/articles" }
          ]
        }
      ]
    }
  }
}
```

Host the Android file at `/.well-known/assetlinks.json` with `com.example.reader` and the real signing fingerprint. Host the iOS file at `/.well-known/apple-app-site-association` with the real Apple Team ID and this path rule:

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["TEAMID.com.example.reader"],
        "components": [{ "/": "/articles/*" }]
      }
    ]
  }
}
```

Build and install the app again, verify both association files, then test article links on Android and iOS. The route must still validate the article ID and handle missing articles.

## Key takeaways

- Custom schemes, Android App Links, and iOS Universal Links are configured differently.
- Android's package and signing fingerprint must match `assetlinks.json`.
- iOS's team/bundle ID and `applinks:` domain must match the AASA file.
- Association files must be valid, public JSON served over HTTPS at their exact well-known paths.
- Rebuild native apps after changing linking configuration and test actual installed builds.

## References

- [Expo linking configuration](https://docs.expo.dev/linking/overview/)
