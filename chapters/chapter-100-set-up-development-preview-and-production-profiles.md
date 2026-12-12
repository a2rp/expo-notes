# Chapter 100 - Set Up Development, Preview, and Production Profiles

Build profiles describe how an app should be built for different purposes. A development build supports debugging, a preview build helps test a release-like binary, and a production build is intended for store distribution. Keep their identifiers, endpoints, and credentials distinct where needed.

## 1. Create `eas.json`

The `eas.json` file contains named build profiles. A simple shape could be:

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {}
  }
}
```

This is a starting example. Build options evolve, and platform-specific requirements may need additional settings. Validate with the installed CLI and the project's target platforms.

## 2. Development profile

Use a development profile for a custom development client connected to the local JavaScript bundler. It should use test accounts and development service settings. Native changes require rebuilding this client.

## 3. Preview profile

A preview profile creates an installable build for internal testing. Test the actual workflows and production-like performance without exposing it as a public store release. Use non-production accounts and safe test data.

## 4. Production profile

Production builds should use release configuration, stable app identifiers, proper signing, and production service endpoints. Avoid debug menus, test credentials, or unrestricted internal distribution settings.

## 5. Share configuration safely

Commit `eas.json` because it describes reproducible build profiles. Keep secrets out of this file. Reference protected environment values or service-managed credentials using the supported workflow. Public build variables can still be extracted from the installed app.

## 6. Choose a profile explicitly

Use the intended profile for the platform and operation. Before starting a hosted build, verify the selected profile and project identity. A profile name alone does not prove its environment values are correct.

## Exercises with answers

### Exercise 1

**Question:** Which profile is intended to include developer tooling and connect to a bundler?

**Answer:** Development.

### Exercise 2

**Question:** Which profile helps teammates install and test a release-like app before store submission?

**Answer:** Preview/internal distribution.

### Exercise 3

**Question:** Should a production profile contain a private API key in `eas.json`?

**Answer:** No. Use a supported protected secret system, and keep privileged keys server-side whenever possible.

### Exercise 4

**Question:** Does naming a profile `production` automatically make its endpoint production?

**Answer:** No. Configure and verify the environment values explicitly.

## Coding challenge: review profile separation

**Task:** Create a profile plan for one app with development, internal testing, and store builds.

**Solved answer:**

```text
development: custom dev client, development endpoint, test accounts
preview:     installable internal build, staging endpoint and test data
production:  store-ready build, production endpoint, release signing
```

Keep the same production application identifiers across production releases. If preview needs a different installable identity, configure it deliberately and verify it does not overwrite production installs.

## Key takeaways

- Use separate build profiles for development, preview, and production.
- Configure endpoints, identifiers, and distribution intent explicitly.
- Keep `eas.json` reproducible while storing secrets in protected systems.
- Verify the selected profile and resolved config before each build.

## References

- [EAS Build configuration](https://docs.expo.dev/build/eas-json/)
