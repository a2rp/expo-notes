# Chapter 016 — Connect a Phone to the Development Server

A physical phone is a useful test device because it has a real touch screen, camera, sensors, and mobile network behavior. During development, Expo Go or a development build connects the phone to the server running on your computer. Both devices need a working network path between them.

## Learning Goals

- Connect a phone to an Expo development session.
- Understand local-network and tunnel connections.
- Check the current QR code and server address.
- Diagnose common Wi-Fi, VPN, firewall, and stale-session problems.
- Test the app on the same phone after code changes.

## Prepare Both Devices

1. Connect the phone and computer to a network that permits local communication.
2. Start the Expo server in the project root with `npx expo start`.
3. Confirm the terminal displays a QR code for the current project.
4. Open Expo Go or your development build on the phone.
5. Scan the current QR code and wait for the bundle to load.

The exact scanning flow can differ by phone platform and client version. On iOS, the system camera can often open a development link; on Android, scanning from Expo Go is a common route. Use the method shown by your client.

## Local Network Mode

On a local network, the development URL usually contains the computer's local address. The phone must be able to reach that address. A typical home network allows devices to communicate; guest Wi-Fi often blocks communication between clients.

```text
Computer running server: 192.168.x.x on the local network
Phone:                   connected to the same reachable network
Result:                  phone client requests the project bundle
```

The example address is illustrative. Your own address and port are chosen by the server and network. Do not copy another person's local address.

## Use Tunnel Mode When Local Reachability Fails

If the router isolates devices or a VPN prevents direct access, try the tunnel option:

```sh
npx expo start --tunnel
```

Tunnel traffic travels through an intermediary and can work across restrictive networks, but it may be slower. Use it as a development connection method, not as a production hosting solution. If the tunnel is unavailable, check the terminal message and try again later or use a network that permits local device communication.

## Diagnose Connection Problems Step by Step

### The camera opens a link but the app cannot load

- Confirm the server is still running.
- Confirm the QR code came from this project's terminal.
- Check that the phone has network access.
- Try local mode on a shared network or tunnel mode.

### The phone and computer use the same Wi-Fi but still cannot connect

The router may enable client isolation. A VPN may route traffic differently. A firewall may block the development server port. Try a personal hotspot you control or tunnel mode, and check only the specific firewall rule involved.

### The app shows an older bundle

Close the old development session, verify the active terminal belongs to the intended project, and scan its latest QR code. The phone may have opened a previous link from browser history.

### The QR code does nothing

Use the app's scan option or open the link through the supported phone flow. Make sure the client app is installed and the current project is compatible with it.

### A VPN is active

Some VPNs block access to local devices. Temporarily test with the VPN's approved local-network setting or use a tunnel mode. Avoid turning off required security controls on a managed computer; ask the network administrator if the device is managed.

## Verify the Phone Is Really Connected

Make a small visible change and save it:

```tsx
<Text>Phone connection check: 1</Text>
```

Change the number to `2`. If the connected app refreshes and displays the new value, it is receiving the latest project bundle. You can also change a style to confirm the screen is not simply showing static cached text.

Keep a small status label during early setup:

```tsx
<Text>Running on my test phone</Text>
```

Remove temporary debugging labels before release.

## Security and Network Habits

- Do not expose development servers to untrusted public networks.
- Use a trusted Wi-Fi network or an approved tunnel method.
- Do not disable the whole firewall to solve one connection issue.
- Do not paste private network details into public issue reports.
- Stop the server when you are done developing.

The development server can expose project code to devices that can reach it. Keep it on a network you trust.

## Exercises — With Answers

### 1. What must be true for a direct LAN connection?

**Answer:** The phone must be able to reach the computer's development server over the local network; being on the same Wi-Fi name alone is not always enough.

### 2. When is tunnel mode useful?

**Answer:** When local network isolation, a VPN, or firewall routing blocks direct phone-to-computer traffic.

### 3. Why should you scan the current QR code?

**Answer:** It points to the current development session and project. An older code may refer to a stopped server or another project.

### 4. What is a safe first step when the phone displays stale content?

**Answer:** Confirm the current project terminal is running, save the edited file, and reopen the current QR session before clearing caches.

### 5. Should you turn off the entire firewall to test Expo Go?

**Answer:** No. Inspect the specific blocked connection and use a trusted network or tunnel, keeping broader security protections enabled.

### 6. How do you confirm the phone is receiving code changes?

**Answer:** Save a small visible edit and verify that the open app refreshes to show it.

## Coding Challenge — Make a Connection Checklist

Write a helper that returns next steps based on whether the server is running, the phone can reach the computer, and the QR code is current.

### Solution

```ts
type ConnectionCheck = {
  serverRunning: boolean;
  phoneCanReachComputer: boolean;
  qrCodeIsCurrent: boolean;
};

function connectionSteps(check: ConnectionCheck): string[] {
  const steps: string[] = [];

  if (!check.serverRunning) steps.push('Start the server from the project root.');
  if (!check.qrCodeIsCurrent) steps.push('Scan the QR code from the active terminal.');
  if (!check.phoneCanReachComputer) {
    steps.push('Check Wi-Fi reachability or try the tunnel connection mode.');
  }

  return steps.length ? steps : ['Connection checks look ready; open the app and test a saved edit.'];
}

console.log(connectionSteps({
  serverRunning: true,
  phoneCanReachComputer: false,
  qrCodeIsCurrent: true,
}));
// ['Check Wi-Fi reachability or try the tunnel connection mode.']
```

Test the all-ready case and the case where the server is stopped and the QR code is old. The helper provides advice; the user still needs to verify the actual connection.

## Chapter Checkpoint

You are ready to continue when you can scan the current project's code, tell LAN and tunnel modes apart, and check network reachability without broadly weakening security.

## References

- [Expo Go on a device](https://docs.expo.dev/get-started/set-up-your-environment/?platform=android)
