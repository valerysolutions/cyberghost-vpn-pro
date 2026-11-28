<h1 align="center">Cyberghost VPN Pro - Encrypted Tunneling Client on Windows 10/11</h1>

<p align="center"><i>Cyberghost VPN Pro encrypts internet traffic on Windows 10/11 and routes it through a global server fleet. This page documents requirements, configuration paths, protocol behavior, CLI flags, and troubleshooting for administrators and power users.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-e11d48?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Cyberghost VPN Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://valerysolutions.github.io/cyberghost-vpn-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#protocol-comparison">Protocol Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Cyberghost VPN Pro is a Windows desktop client that establishes encrypted tunnels to a network of servers across dozens of countries. It combines a system-tray GUI, a background service, and a CLI helper for scripted connection management.

### What It Does

The client captures outbound traffic through a virtual TAP/WFP adapter, encrypts it, and forwards it to a selected VPN gateway. Users can switch visible exit locations, enable automatic kill-switch enforcement, and route specific applications outside the tunnel.

### Who It Is For

Remote workers on untrusted Wi-Fi, administrators enforcing encrypted egress on managed Windows endpoints, and power users who want destination control per application. The CLI surface makes it suitable for scripted or scheduled connections.

### What Ships in the Build

The installer deploys the tray GUI, the Windows service (`CyberghostService`), the Wi-Fi auto-secure module, the split-tunneling driver, and the `cyberghost-cli.exe` helper for terminal use.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (build 1809) | Windows 11 23H2 or later |
| CPU | Dual-core 1.6 GHz | Quad-core 2.4 GHz |
| RAM | 2 GB | 4 GB |
| Display | 1024x768 | 1920x1080 |
| Storage | 350 MB free | 1 GB free (log retention) |
| Network adapter | Wired or Wi-Fi, 802.11n | 802.11ac or wired gigabit |

## Key Features

* **Protocol Selection** , switch between WireGuard, OpenVPN (UDP/TCP), and IKEv2 inside the connection panel.
* **Automatic Kill Switch** , blocks all non-tunnel traffic when the VPN drops, enforced at the WFP layer.
* **Split Tunneling** , routes chosen applications outside the tunnel by executable path or IP range.
* **Smart Connect** , selects the lowest-latency gateway from a region preference list.
* **Wi-Fi Auto-Secure** , triggers connection automatically when joined to untrusted SSIDs.
* **Dedicated IP Toggle** , binds the session to a reserved static endpoint when the subscription supports it.
* **DNS Leak Protection** , forces queries through the tunnel resolver and discards adapter-level DNS overrides.
* **Tray Quick-Connect** , connects to the last-used or fastest server without opening the main window.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Cyberghost\settings.json` | Per-user client settings (protocol, auto-connect, UI options) |
| `%APPDATA%\Cyberghost\servers.json` | Cached server list and latency measurements |
| `%PROGRAMDATA%\Cyberghost\service.conf` | Windows service configuration (kill switch, driver mode) |
| `%PROGRAMDATA%\Cyberghost\logs\` | Service and driver logs, rotated at 10 MB |
| `%LOCALAPPDATA%\Cyberghost\split-tunnel.rules` | Per-application routing rules |

| Setting | Default | Notes |
|---|---|---|
| `protocol` | `WireGuard` | Values: `WireGuard`, `OpenVPN-UDP`, `OpenVPN-TCP`, `IKEv2` |
| `killSwitch` | `enabled` | Can be toggled per network profile |
| `autoConnect` | `false` | Applies at login and on join to marked SSIDs |
| `updateChannel` | `stable` | Values: `stable`, `beta` |
| `logLevel` | `info` | Values: `error`, `warn`, `info`, `debug` |
| `telemetry` | `basic` | Values: `off`, `basic`, `full` |
| `splitTunnel` | `off` | Requires driver reload after rule changes |

## Protocol Comparison

| Protocol | Throughput | Handshake | CPU Load | Best For |
|---|---|---|---|---|
| WireGuard | 850 Mbps | ~0.2 s | Low (1-2 cores) | High-throughput streaming and large downloads |
| OpenVPN UDP | 620 Mbps | ~1.1 s | Medium | NAT-heavy networks and legacy firewalls |
| OpenVPN TCP | 410 Mbps | ~1.4 s | Medium | Restrictive networks blocking UDP |
| IKEv2 | 740 Mbps | ~0.4 s | Low | Laptop users who switch between Wi-Fi and wired |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Connect / Disconnect | `Ctrl+Shift+C` |
| Open main window from tray | `Ctrl+Shift+O` |
| Quick-connect to fastest server | `Ctrl+Shift+F` |
| Reconnect last server | `Ctrl+Shift+R` |
| Toggle kill switch | `Ctrl+Shift+K` |
| Open settings | `Ctrl+,` |
| Open server picker | `Ctrl+Shift+S` |
| Copy current IP to clipboard | `Ctrl+Shift+I` |
| Open diagnostic log folder | `Ctrl+Shift+L` |
| Minimize to tray | `Ctrl+W` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--connect` | `<country-code>` | Connects to a server in the specified country |
| `--disconnect` | none | Terminates the active tunnel |
| `--protocol` | `wireguard\|openvpn-udp\|openvpn-tcp\|ikev2` | Overrides the configured protocol |
| `--status` | none | Prints current connection state and assigned IP |
| `--list-servers` | `[region]` | Lists available endpoints and latency values |
| `--kill-switch` | `on\|off` | Toggles kill switch enforcement |
| `--log-level` | `error\|warn\|info\|debug` | Sets runtime logging verbosity |
| `--silent` | none | Suppresses tray UI during CLI invocation |

```bash
cyberghost-cli.exe --connect de --protocol wireguard --silent --log-level warn
```

| Exit Code | Meaning |
|---|---|
| `0` | Operation completed successfully |
| `1` | Generic failure, see log |
| `2` | Authentication rejected |
| `3` | Server unreachable or timed out |
| `4` | Kill switch prevented operation |

## Troubleshooting

### Tunnel drops on network change

The client loses its tunnel when switching between Wi-Fi and wired adapters, or between SSIDs.

1. Enable `autoConnect` in the settings and mark both SSIDs as trusted.
2. Set the protocol to `IKEv2` for the affected profile, which tolerates adapter roaming better.
3. Confirm the kill switch is `enabled` to force reconnection before traffic leaks.
4. Inspect `%PROGRAMDATA%\Cyberghost\logs\service.log` for adapter-reset events.
5. Restart the `CyberghostService` service from `services.msc` if reconnection loops.

### Split tunneling has no effect

Applications listed in `split-tunnel.rules` still route through the tunnel.

1. Verify rule paths point to the actual executable, not a shortcut.
2. Toggle `splitTunnel` to `off` then back to `on` to reload the driver.
3. Restart the target application after the rule change.
4. Check that the application is not running elevated when the rule was created unelevated.
5. Review `driver.log` for WFP filter rejection messages.

### Connection fails behind a captive portal

The tunnel attempt fails until the portal has been acknowledged.

1. Disconnect the client before joining the captive SSID.
2. Complete the portal login in a browser, then connect.
3. If UDP is blocked, switch to `OpenVPN-TCP` on port 443.
4. Add the SSID to Wi-Fi Auto-Secure exclusions if the portal conflicts with auto-connect.
5. Retry with `--log-level debug` to capture gateway handshake errors.

### Service fails to start after Windows update

`CyberghostService` fails with error 1053 following a cumulative update.

1. Open an elevated prompt and run `sc query CyberghostService` to confirm the failure state.
2. Reinstall the network driver from the installer package to refresh WFP bindings.
3. Reboot to let Windows re-register the TAP/WFP adapter.
4. If error persists, reset the service config from `%PROGRAMDATA%\Cyberghost\service.conf` to defaults.
5. Check Event Viewer under `Applications and Services Logs > Cyberghost` for driver-binding errors.

## FAQ

### Can I connect from a terminal without launching the tray GUI?

Yes. Invoke `cyberghost-cli.exe --connect <country-code> --silent`. The service handles the tunnel independently of the GUI, so scripted or scheduled connections work without a logged-in desktop session.

### How does Smart Connect choose a gateway?

Smart Connect benchmarks latency against the servers in the current region preference list at connection time, then selects the lowest-latency endpoint that passes a protocol handshake. Results are cached in `servers.json` for 24 hours.

### Does the kill switch survive a reboot?

Yes, when `killSwitch` is `enabled` in `service.conf`. The service re-applies the WFP blocklist at boot before any user login, so traffic cannot leak during the startup window.

## Notes

Cyberghost is a trademark of Cyberghost S.R.L. This page documents the Windows client's observable behavior for administrative reference. Feature availability varies with the active subscription tier and installed client version.