# Chapter 107 - Understand Update Channels, Branches, and Runtime Versions

Update channels, branches, and runtime versions control which app builds receive which JavaScript updates. Understanding the mapping helps prevent development code from reaching production users and keeps native-incompatible updates away from older binaries.

## 1. Branches group update history

A branch is a named line of update releases. Teams commonly maintain development, preview, and production branches, but naming is a project choice. Publish only after confirming the target branch.

## 2. Channels connect builds to branches

A build profile can specify an update channel. Installed apps use that channel to find updates, and the channel maps to a branch. A production binary should point to the production channel; preview builds should point to a test channel.

Illustrative `eas.json` shape:

```json
{
  "build": {
    "preview": { "channel": "preview" },
    "production": { "channel": "production" }
  }
}
```

Confirm the current configuration schema supported by the installed CLI. Review the resolved config before building.

## 3. Runtime versions separate native compatibility

An update can only run on binaries with compatible native code. Runtime versioning helps route an update to the right native app builds. If native dependencies or configuration change, create a new binary and use an appropriate runtime strategy.

## 4. Map the release path

```text
Development build -> development channel -> development branch
Preview build     -> preview channel     -> preview branch
Store build       -> production channel  -> production branch
```

The mapping should be explicit, reviewed, and recorded. Avoid a preview channel that accidentally maps to the production branch.

## 5. Promote updates carefully

Test an update in a lower-risk branch/channel, verify it on the matching runtime, then promote or republish according to the team's release process. Promotion should preserve the intended runtime compatibility and changelog.

## 6. Diagnose “update not received”

- Check the installed build's channel and runtime.
- Confirm the update was published to the branch mapped to that channel.
- Verify platform and runtime compatibility.
- Check that the app's update policy allows checking at the expected time.
- Ensure the device has network access and restart only if the policy applies updates on next launch.

## Exercises with answers

### Exercise 1

**Question:** What does a channel do in the build/update setup?

**Answer:** It routes an installed build to the update branch configured for that channel.

### Exercise 2

**Question:** Why should preview and production builds use separate channels?

**Answer:** It prevents test updates from being delivered to production users.

### Exercise 3

**Question:** What problem does runtime versioning prevent?

**Answer:** It helps stop an update that requires different native code from being applied to an incompatible binary.

### Exercise 4

**Question:** A production build does not receive a preview update. What should be checked first?

**Answer:** Verify its channel-to-branch mapping; the separation may be working as intended.

## Coding challenge: audit release routing

**Task:** Detect a dangerous mapping where production builds use a preview channel.

**Solved answer:**

```tsx
type Routing = { profile: string; channel: string };

function routingIssues(values: Routing[]): string[] {
  const issues: string[] = [];
  for (const value of values) {
    if (value.profile === 'production' && value.channel !== 'production') {
      issues.push('Production profile must use the production channel.');
    }
    if (value.profile !== 'production' && value.channel === 'production') {
      issues.push(`${value.profile} must not publish directly to production.`);
    }
  }
  return issues;
}

routingIssues([
  { profile: 'preview', channel: 'preview' },
  { profile: 'production', channel: 'production' },
]); // []
```

Extend the check to validate runtime strategy and actual branch mapping from the resolved configuration before a release.

## Key takeaways

- Channels map installed builds to update branches.
- Keep development, preview, and production routing separate.
- Runtime versions protect native compatibility.
- Verify the installed build's channel, branch mapping, runtime, and update policy when debugging.

## References

- [EAS Update channels](https://docs.expo.dev/eas-update/eas-cli/)
