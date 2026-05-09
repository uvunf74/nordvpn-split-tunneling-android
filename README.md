# NordVPN Split Tunneling Android: Complete Setup Guide — How to Enable It, Which Apps to Exclude, Why It's Not Working, and Is It Available on iOS? (Includes All Plan Pricing)

If you've ever connected to NordVPN on your Android phone and immediately thought, *wait, why can't I check my banking app or access local content now* — you've stumbled into exactly the problem split tunneling exists to solve.

Most people turn on a VPN and then spend ten minutes disabling it because one app doesn't like it. Then they forget to turn it back on. Then they wonder why they're not protected anymore. This cycle is exhausting, and NordVPN's split tunneling feature on Android breaks it completely.

Here's everything you need to know about how it works, how to set it up, what to do when it breaks, and which plan you need to get access to it.

---

## What Is NordVPN Split Tunneling, Really?

The simple version: split tunneling lets you decide which apps go through the VPN and which ones use your regular internet connection — simultaneously, on the same device.

VPN split tunneling divides your internet traffic into two routes. One route goes through the encrypted VPN tunnel, so the apps and websites you access see the VPN server's IP address. The other route connects directly to the internet without VPN encryption, using your normal connection and real IP address. 

So instead of flipping the whole VPN on and off constantly, you just tell NordVPN: *hey, route Netflix through the VPN tunnel, but let my banking app and local food delivery service talk to the internet directly.* Both things happen at the same time, on the same phone, no juggling required.

With NordVPN split tunneling, you're not locked into an all-or-nothing setup.  That's the core appeal. It's flexible in a way that most VPN setups simply aren't.

---

## Why Would You Actually Use It on Android?

People reach for split tunneling for a few different reasons, and honestly most of them make a lot of sense once you think about it.

**Speed without sacrificing protection.** Streaming, gaming, and video calls don't always need VPN encryption — they just need fast connections. By splitting your traffic, you stay protected without sacrificing performance for high-bandwidth activities like gaming or video calls, and you can still access local news sites and services. 

**Local content and geo-unlocked content at the same time.** This is a big one for travelers. You can watch videos or share files under the protection of NordVPN, all while browsing local content that doesn't require a VPN to protect you.  Local restaurant apps, news sites, and location-aware services often break or give you the wrong region when connected to a VPN — split tunneling keeps them working normally.

**Banking apps and financial services.** Many banking apps flag VPN connections as suspicious and refuse to load. With split tunneling, you exclude your bank from the tunnel entirely and access it with your real IP, while everything else stays protected.

**Local network access.** VPN encryption may sometimes stop your device from connecting to other devices on your local home network (LAN). Split tunneling lets you access printers, smart home appliances, and other LAN devices without giving up your VPN protection. 

---

## How to Enable NordVPN Split Tunneling on Android: Step by Step

The process is straightforward once you know where to look. Here's the exact path:

**Step 1:** From the NordVPN app, tap on the **Profile** icon, then tap the settings icon.

**Step 2:** Toggle the switch at the top of the screen to enable split tunneling.

**Step 3:** Tap the **Manage apps** button.

**Step 4:** Tap the **+** next to the apps you want excluded from your secure VPN connection. 

That's the "exclude mode" — you're telling NordVPN which apps should bypass the tunnel and go through your regular connection. Everything else remains encrypted by default.

Note: The Split Tunneling selection list will show only the currently opened applications on your device. Alternatively, press the **Browse apps** button to search for your preferred application on your device. 

There's also a reverse mode. Sometimes, split tunneling can also work in reverse — you choose which apps and services should use the VPN to connect to the internet. Other apps and services will use your regular connection.  This is useful if you only want one or two apps going through the VPN and everything else using your normal connection.

**To turn split tunneling off on Android:** Go to "Profile," "Settings," and "Split tunneling." In the new screen, toggle split tunneling off. 

👉 [Get NordVPN and unlock split tunneling on Android](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144)

---

## Is NordVPN Split Tunneling Available on iOS (iPhone/iPad)?

Short answer: no — and this is one of the more common sources of frustration among NordVPN users who switch between Android and iPhone.

Split tunneling is available with NordVPN on Android, Android TV, and Windows devices.  iOS is not on that list, and it's not just a NordVPN limitation — it's an Apple one. iOS has strict restrictions on how VPN apps can manage network traffic, which makes app-based split tunneling essentially impossible to implement cleanly on the platform.

NordVPN's split tunneling is limited to Windows 7, 8, 10, 11, Android mobile devices, and Android TV. It is not available on macOS or iOS. 

If you're on an iPhone and need split tunneling-like behavior, your best workaround is to use the NordVPN browser extension for Chrome or Firefox and exclude specific websites there. The "Exclude from VPN" feature in the NordVPN proxy extension allows you to split your browser traffic — you can specify the URLs and domains you want to access with your real IP address and unencrypted traffic.  It's not the same as full app-based split tunneling, but for browser-specific needs, it does the job.

---

## NordVPN Split Tunneling Not Working on Android? Common Fixes

Even when split tunneling is set up correctly, it can occasionally misbehave. Here's how to work through the most common problems:

### Apps Are Still Going Through the VPN After Being Excluded

You've set NordVPN to App-Exclusion mode, meaning only selected apps should use the VPN, and everything else uses your regular connection. But apps not on your list are still showing a VPN IP address, or the ones on your list aren't connecting at all. 

**Fix:** Remove those apps from the split tunneling list, save, and re-add them. Then fully close and relaunch the apps — they need to restart after the rule changes.

### The Split Tunneling Option Is Grayed Out or Missing

On Windows, split tunneling works on the NordVPN desktop app but not the Windows Store version. On Android, it's supported but depends on your app version. 

**Fix:** Update the NordVPN app through the Google Play Store. This is the most common reason the feature disappears or becomes inaccessible.

### Always-On VPN Is Interfering

Go to your Android Settings → Network & Internet → VPN. Tap the gear icon next to NordVPN and check for options like "Always-on VPN" or "Block connections without VPN." If these are enabled, they might interfere with split tunneling. 

Disable those system-level VPN settings and try again.

### General Reset Approach

The recommended steps are: reset the application (following the reset instructions in the app), reinstall the NordVPN application, and reset the network — keeping in mind that this also resets Wi-Fi networks and passwords, VPN, and APN settings you've used before. 

Force stop the NordVPN app by going to your Android's Settings → Apps → NordVPN → Force Stop. Restart your Android device. Then open NordVPN again, connect, and test split tunneling. 

### One More Thing Worth Knowing

NordVPN notes a known issue where some applications or services might not function as expected when excluded from the VPN using the split tunneling feature. While the excluded application might see your ISP's IP address, the computer still uses NordVPN's DNS servers to route internet traffic. This situation causes a conflict for the application, as it sees DNS requests using one IP address, but the endpoint has a different one. 

If a specific app behaves oddly after exclusion, this DNS mismatch is likely the culprit. In most cases, it's more of an inconvenience than a real security issue, and NordVPN's support team is the best next stop for persistent edge cases.

---

## Is It Safe to Use Split Tunneling?

It's safe — with a clear-eyed understanding of what you're doing. Split tunneling divides your internet traffic: some data flows through the encrypted VPN tunnel, while the rest travels directly over your normal connection. If you're not cautious about which apps or services are routed outside the VPN, this division can open doors for attackers or leave sensitive information exposed. 

The practical rule is simple: keep anything involving passwords, financial data, or sensitive communications inside the VPN tunnel. Let streaming apps, games, local delivery apps, and public-info browsing use your regular connection. Split tunneling is terrific for securing sensitive data while accomplishing high internet speeds on non-data-sensitive apps. 

---

## NordVPN Plans: Which One Gets You Split Tunneling?

Here's the good news: split tunneling is available on **every NordVPN plan**, including the base-level Basic tier. You don't need to pay for a premium tier just to unlock this feature — it's a core VPN function, not an add-on.

What the tiers differ on is the extra tools bundled alongside the VPN. Here's the full breakdown:

| Plan | Key Features | Monthly (1-month) | Monthly avg (1-year) | Monthly avg (2-year) | Purchase |
|------|-------------|-------------------|----------------------|----------------------|----------|
| **Basic** | VPN (up to 10 devices), Threat Protection Lite, split tunneling | $12.99 | $4.59 | $2.99–$3.09 |  [Get Basic](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Plus** | Everything in Basic + Threat Protection Pro, NordPass password manager | $15.29 | $5.49 | $3.59–$3.89 |  [Get Plus](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Complete** | Everything in Plus + 1 TB NordLocker encrypted cloud storage + scam call protection | $17.29 | $6.49 | $4.99–$5.39 |  [Get Complete](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Prime** | Everything in Complete + NordProtect (identity theft insurance, credit monitoring, cyber extortion protection) | $25.29 | $8.09 | $6.99 |  [Get Prime](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |

All plans come with up to 10 simultaneous device connections and a 30-day money-back guarantee, so you can try the service completely risk-free. 

The longer the plan you choose, the better overall value you get — with 2-year subscriptions offering the steepest discounts. 

A few things worth noting about plan availability: NordVPN Complete isn't available in all regions — including the UK, France, Germany, Italy, Sweden, and the Netherlands. NordVPN Prime is exclusive to the US.  If you're outside the US and don't see the Prime plan, that's expected.

For most Android users who just want split tunneling and solid VPN performance, the **Basic 2-year plan** is the obvious starting point. If you spend a lot of time browsing on potentially sketchy networks or want malware protection on top of the VPN, **Plus** is worth the small step up.

👉 [See current NordVPN deals and start a free trial](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144)

---

## Which Apps Should You Actually Exclude on Android?

No one-size-fits-all answer here, but a sensible starting list for most people:

- **Banking and financial apps** — Most flag VPN connections and won't load properly without exclusion
- **Local food delivery and ride-hailing apps** — These need your real location to function correctly
- **Local news and streaming services** — Country-specific services often require a local IP
- **Online gaming** — If you're playing a game that doesn't require geo-unlocking, direct connections are faster with less latency
- **Smart home apps** — Anything that needs to communicate with devices on your local network

Keep inside the tunnel: anything involving logins, personal data, financial transactions (when not using a banking app), or browsing you'd prefer to keep private from your ISP.

---

## Quick Summary

NordVPN split tunneling on Android is a genuinely useful feature that's easy to set up and solves real everyday frustrations — banking apps refusing to load, local services breaking, speeds taking a hit on apps that don't need encryption. The setup is just a few taps inside the app, the two-mode system (exclude or include) covers most use cases, and it ships with every plan.

iOS users are out of luck on the native app side, but the browser extension workaround covers a decent chunk of the same ground for web-based situations.

If you haven't tried it yet, NordVPN offers a 3-day free trial on Android and a 30-day money-back guarantee across all plans — either way, you can test the whole thing without any real risk.

👉 [Try NordVPN on Android free for 3 days](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144)
