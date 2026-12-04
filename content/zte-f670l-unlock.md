---
title: "Unlocking an Airtel ZTE F670L ONT"
date: "2026-10-31"
description: "How I opened telnet, cleared the region lock, restored PPPoE and SIP, and reached bridge mode on an Airtel Xstream ZTE F670L."
category: 'Tutorial'
writing: false
published: true
tags: ["networking", "zte", "ont", "airtel", "homelab"]
---

## The region lock is one number

The ONT stores a region code in its config. Airtel India provisions **35**. The stock manufacturer code is **198**. The region code controls several behaviors. You cannot edit the WAN profile freely, and the bridge-mode option is hidden or absent.

Changing the code back to 198 is the whole unlock. The rest is getting a shell and rebuilding your connection.

This is ISP equipment. Unlocking it voids your warranty and support with Airtel, can break the ONT, and may violate the ISP's terms of service. Do it only on hardware you are allowed to modify.

## Back up before you touch anything

`upgradetest sdefconf 198` resets every setting to factory defaults. The connection drops, and you re-enter everything by hand.

Take screenshots of these first:

- The **WAN** page under **Network**, which shows the PPPoE username, the VLAN ID, and the 802.1p priority
- The **VoIP** page under **Voice**, which shows the SIP account
- Any WiFi SSID and password you need
- The firmware version from the status page

Settle the PPPoE password while the line still works. The username looks like `0XXXXXXXXXXX_dsl@airtelbroadband.in`. The password is usually your Airtel account number from the Thanks app. On lines converted from DSL to fiber, it is the old Relationship ID from an Xstream eBill instead.

## Opening telnet

Telnet is disabled on this firmware. The factory-mode handshake enables it and returns temporary credentials:

```sh
uv run zte_unlock -i 192.168.1.1
```

`uv run` creates the virtualenv and installs the two dependencies, `cryptography` and `psutil`. The tool prints a telnet username and password when it succeeds.

The interface must use the fixed MAC address `00:07:29:55:35:57`. Windows will not set a `00:`-prefixed MAC on a wireless adapter, so use Ethernet. To check the interface before you start:

```sh
uv run zte_unlock -i 192.168.1.1 --check-mac
```

If every attempt fails, pass your real web UI credentials. Airtel locks the built-in factory account about a month after activation:

```sh
uv run zte_unlock -i 192.168.1.1 -u <webui_user> -w <webui_password>
```

Then log in with `telnet 192.168.1.1`. Credentials rotate on every reboot, so a login that worked yesterday can fail today. Run the tool again.

## Clearing the lock

From the telnet shell:

```sh
upgradetest sdefconf 198
```

Use the bare command. The variant `setmac 4 198/upgradetest sdefconf 198` from the source thread fails. Removing the `setmac` part made the command succeed.

To undo it:

```sh
upgradetest sdefconf 35
```

Setting the code back to 35 lets TR-069 push the Airtel profile again. That restores PPPoE and SIP if you lost them. The change is reversible.

## Restoring PPPoE

The connection is dead after the unlock. Open **Network**, then **WAN**, and rebuild the connection as PPPoE with the username and password from your screenshot.

Get the VLAN ID right. A wrong VLAN looks exactly like a wrong password. Leave 802.1p as it was.

Uncheck "Default gateway" if a downstream router will act as the gateway. Leave it checked if the ONT routes for you.

## Restoring SIP

On the **VoIP** page under **Voice**, enter the account as your landline number in E.164 form: `+91` and no leading zero. The authorization username is that number followed by `@<state>.ims.airtel.in`. The password is the one from your screenshot.

Bihar and Jharkhand both use `bh` as the state code. Other circles use their own codes. If the values do not authenticate, recover them from the ISP profile instead of guessing.

## Bridge mode, optional

First check that the **Software Upgrade** page exists under **System Management**. If Airtel removed that page, this section will not work for you.

The bridge option is present on the WAN page but hidden. On current firmware, the setting does not survive a reboot. The fix is a downgrade to `V9.0.11P1N40`, a 2022 build, even though the page calls it an upgrade. Verify the image hash, upload it, and let the ONT reboot.

Then open the **WAN** page under **Network**. Right-click the connection-type dropdown, choose Inspect, and delete the `hidden` attribute on the `bridge` option. Select Bridge and save.

Bridge mode alone passes no traffic. Bind it to a LAN port on the **Port Binding** page under **Network**. Set that port's DHCP Port Control to Internet, and match the VLAN and 802.1p of the routed WAN profile. Untick the same port on the routed profile. A port in two profiles has undefined behavior.

Run Ethernet from that LAN port to your router's WAN port, and dial PPPoE there. Leave VLAN tagging off on the router. Turn the ONT's WiFi off while it bridges. Otherwise, two DHCP servers run on one segment.

## Firmware compatibility

| Firmware | Telnet | `sdefconf 198` | Bridge trick |
| --- | --- | --- | --- |
| `V9.0.10P18N2B` | works | works | no, reverts on reboot |
| `V9.0.11P1N40` | n/a | n/a | works, persists |
| `V9.0.10P18N3D` | broken | n/a | broken |

## When it fails

Remember this error. It repeats across all five retries:

```
step [2] send sq: unknown error
```

Steps 0 and 1 succeeding means the tool reached the ONT. Step 2 sends the payload, and the firmware rejects it. The firmware has changed its HTTP handler. The headers and the MAC address are not the problem. On `18N3D` and later, neither telnet nor the bridge trick works, and the repo has no workaround.

## Source

The procedure and the command came from `@BornArcher8` and the [India broadband forum](https://broadband.forum/) threads on F670L telnet access, bridge mode, and SIP setup. The SIP values and the downgrade path came from my own trial and error.

Code and the full walkthrough: [rishavnandi/zte_f670l_unlock](https://github.com/rishavnandi/zte_f670l_unlock).
