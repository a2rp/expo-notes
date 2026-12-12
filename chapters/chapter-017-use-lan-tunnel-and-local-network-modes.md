# Chapter 017 — Use LAN, Tunnel, and Local Network Modes

An Expo development server can be reached in different ways. The connection mode determines how a phone, emulator, or browser finds the server. Understanding the path helps you choose a fast connection and diagnose why one device can open the app while another cannot.

## Learning Goals

- Explain localhost, LAN, and tunnel connections.
- Choose a connection mode for a device and network.
- Recognize client isolation, VPN, and firewall effects.
- Use a repeatable troubleshooting sequence.
- Avoid unsafe network workarounds.

## Three Connection Paths

### Localhost

`localhost` means “this same computer.” It is useful when the browser and server run on one machine. A phone's `localhost` is the phone, not your computer, so entering `http://localhost:...` on the phone will not normally reach the computer's server.

An Android emulator may have a special route to the host computer, and development tools can configure that path for you. Prefer the Expo launch options rather than guessing an address.

### LAN

LAN mode connects through a local IP address on a network shared by the devices. It is usually fast. The phone must be able to route to the computer, and the firewall must permit the development server connection.

```sh
npx expo start
```

Use the QR code or launch option shown by the server. The exact address and port can vary, so do not hard-code them into app code.

### Tunnel

A tunnel provides a route through a service when direct local access is blocked:

```sh
npx expo start --tunnel
```

It can work across isolated networks, but it adds network hops and may be slower. A tunnel helps development devices reach the server; it is not an app backend or a production deployment.

## How to Choose

| Situation | Good first choice | Reason |
| --- | --- | --- |
| Computer and phone on a trusted home network | LAN | Direct and usually fast |
| Guest Wi-Fi isolates connected devices | Tunnel | Direct client-to-client traffic may be blocked |
| Browser running on the same computer | Localhost or the provided web launch | Client and server share one machine |
| VPN prevents LAN routing | Try the approved local-network option or tunnel | VPN policy may block local routes |
| Slow tunnel but LAN is allowed | LAN | Avoid the extra tunnel route |

Never assume the network path from one situation applies to another. A phone hotspot, office Wi-Fi, and home router can have different rules.

## Understand the Common Network Barriers

- **Client isolation:** the router prevents one Wi-Fi client from connecting directly to another.
- **Guest network:** devices may get internet access but not access to local computers.
- **VPN routing:** the computer may send local traffic into a VPN or block it entirely.
- **Firewall:** incoming connections to the development server's port may be rejected.
- **Captive portal:** the phone or computer needs to accept a Wi-Fi sign-in page before internet access works.
- **Stale address:** reconnecting to Wi-Fi can change the computer's local IP; an old development link may no longer work.

## Diagnose One Layer at a Time

1. **Is the server alive?** Look for the current QR code and ready message in its terminal.
2. **Is this the right project?** Confirm the terminal path and project name.
3. **Is the phone online?** Open a normal page or confirm the Wi-Fi connection.
4. **Can clients reach one another?** Test on a trusted network; guest Wi-Fi may isolate them.
5. **Is a VPN active?** Check approved local network settings; try a tunnel if permitted.
6. **Is a firewall blocking it?** Check the specific Node or development-server rule rather than turning off the firewall.
7. **Is the session stale?** Scan the latest QR code after restarting the server.

Use a tunnel only after understanding that it is a connectivity workaround. If the environment is managed by an employer or school, follow its network policy.

## Example: A Decision Checklist

```text
Phone reaches computer on Wi-Fi?       Yes -> use LAN
Phone has internet but Wi-Fi isolates? Yes -> try tunnel
No network access at all?             Fix Wi-Fi first
Testing browser on same computer?     Use local web launch
```

This is a starting decision, not a guarantee. Confirm success by opening the app and observing a saved code change.

## Example: Restart After a Network Change

If you switch Wi-Fi networks while the server is running:

1. Stop the server with `Ctrl+C`.
2. Connect the computer and phone to the intended network.
3. Run `npx expo start` again.
4. Scan the new code.
5. If direct access fails, check isolation and try tunnel mode.

Restarting refreshes the local network address that the server advertises. Do not keep scanning a QR code from before the network change.

## Common Mistakes

- Typing `localhost` on the phone and expecting it to mean the computer.
- Assuming the same Wi-Fi name guarantees devices can communicate.
- Leaving an old server running and opening its QR code.
- Selecting tunnel mode for every session even when fast LAN is available.
- Disabling a firewall completely instead of adding a narrow development exception.
- Treating a tunnel as a secure production deployment service.

## Exercises — With Answers

### 1. What does `localhost` mean on a phone?

**Answer:** The phone itself, not the developer's computer.

### 2. Which mode is usually fastest on a trusted network that permits local traffic?

**Answer:** LAN mode, because the phone can connect directly to the computer.

### 3. Why might a tunnel be slower?

**Answer:** Traffic passes through an intermediary service instead of a direct local path.

### 4. A phone has internet but cannot reach a computer on guest Wi-Fi. What might explain this?

**Answer:** Client isolation may allow internet access while blocking device-to-device connections.

### 5. Should a developer disable all firewall protections to test a project?

**Answer:** No. Identify the specific connection rule or use a trusted tunnel method; keep unrelated protections enabled.

### 6. What should you do after changing Wi-Fi networks?

**Answer:** Restart the development server and scan the fresh QR code so the app uses the current connection details.

## Coding Challenge — Recommend a Connection Mode

Write a function that chooses a suggested mode from the test environment. A tunnel is suggested when devices are isolated or a VPN blocks local routing; localhost is suggested for a browser on the same computer; LAN is the default.

### Solution

```ts
type NetworkInfo = {
  browserOnSameComputer: boolean;
  devicesAreIsolated: boolean;
  vpnBlocksLocalTraffic: boolean;
};

type ConnectionMode = 'localhost' | 'LAN' | 'tunnel';

function recommendMode(network: NetworkInfo): ConnectionMode {
  if (network.browserOnSameComputer) return 'localhost';
  if (network.devicesAreIsolated || network.vpnBlocksLocalTraffic) return 'tunnel';
  return 'LAN';
}

console.log(recommendMode({
  browserOnSameComputer: false,
  devicesAreIsolated: false,
  vpnBlocksLocalTraffic: false,
})); // LAN

console.log(recommendMode({
  browserOnSameComputer: false,
  devicesAreIsolated: true,
  vpnBlocksLocalTraffic: false,
})); // tunnel
```

The recommendation is only a starting point. The developer still needs to verify that the chosen route works and complies with the network's rules.

## Chapter Checkpoint

You are ready to continue when you can explain why localhost, LAN, and tunnel behave differently and troubleshoot the route without disabling broad security protections.

## References

- [Expo CLI options](https://docs.expo.dev/more/expo-cli/)
