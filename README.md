<div align="center">

<img src="assets/revo-logo-256.png" alt="REVO logo" width="112">

<h1 dir="ltr">REVO for Windows</h1>

**2.4.0**

A complete guide to REVO for Windows, from installation and your first connection to DNS, routing, Aether and proxy chains.

[Download 2.4.0](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/download/v2.4.0/REVO-Setup-2.4.0.exe) · [All releases](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases) · [فارسی](README.fa.md) · [REVO for Android](https://github.com/TANKDEMPS3Y/REVO-for-android)

</div>

This public repository contains documentation, screenshots and release downloads for the closed-source REVO application. Independent components are covered by the [third-party notices](THIRD-PARTY.md).

<a href="screenshots/2.4.0/home-en.png"><img src="screenshots/2.4.0/home-en.png" alt="REVO for Windows home screen" width="920"></a>

*REVO for Windows home screen*

> Screenshots use local demonstration profiles. Their names, countries and connection states are examples and do not guarantee the behaviour of your service. The pictured 5 ms value illustrates a local demonstration measurement. Your internet speed and latency depend on your own connection.

## Find your way through this guide

New to REVO? Read installation, your first connection and connection modes in order. Use the index below when you are ready for a specific feature.

### Start here

- [Meet REVO](#overview)
- [Requirements and compatibility](#requirements)
- [Download and installation](#installation)
- [Your first connection](#quick-start)
- [Everyday use and connection tests](#everyday)
- [Choose a connection mode](#modes)
- [Add and organize servers](#imports)

### Profiles and connection features

- [Manage subscriptions](#subscriptions)
- [Manual profiles and complete Xray JSON](#protocols)
- [Aether and country selection](#aether)
- [MasterDNS, CottenDNS, Soar and CottenMax](#dns-tunnels)
- [SOCKS5, HTTP CONNECT and Firefox VPN](#proxies)
- [Build a two-hop proxy chain](#chain)
- [DNS settings and resolver behaviour](#dns)

### Routing and advanced settings

- [Routing presets and Direct Iran](#routing)
- [Custom rules and saved routing profiles](#routing-detail)
- [Use several local proxies](#multi)
- [Advanced network settings and LAN sharing](#network)
- [CPU, memory, battery and data use](#performance)
- [Privacy, credentials and trust](#privacy)

### Help and reference

- [Troubleshooting step by step](#troubleshooting)
- [Frequently asked questions](#faq)
- [Updating and preserving your setup](#updates)
- [Version and component reference](#reference)
- [Glossary](#glossary)
- [Get help and report an issue](#support)


<a name="overview"></a>

## 1. Meet REVO

REVO brings server profiles, subscriptions, local proxies, connection testing and routing into one application. It provides a graphical way to use Xray profiles, Aether, supported DNS tunnels, authenticated proxies and Firefox VPN profiles. You can start with one link and keep the more detailed settings for later.

**A server profile is the information REVO needs to connect.** It can contain an address, a port, a protocol, authentication and transport settings. A subscription is a link that supplies a managed list of profiles. A working profile or the access required by its provider is still needed. Installing REVO alone does not create a paid account, a private server or a guaranteed route to the internet.

### What you can do

- Import a configuration, keep several servers and choose the one you want to use.
- Maintain subscription lists and mark frequently used servers as favourites.
- Compare real-delay measurements and check the current connection.
- Choose a connection mode that suits your applications.
- Create manual Xray, Aether, SOCKS5, HTTP CONNECT and supported DNS tunnel profiles.
- Send selected destinations directly, through the proxy or to a blocking rule.
- Save routing profiles, create a two-hop chain or expose separate local proxy ports for several servers.
- Work in English or Persian with platform-specific settings.

**A good first setup** uses one trusted profile, the default routing settings and a single connection test. After it works, add subscriptions, exceptions and advanced features one at a time.

<a name="requirements"></a>

## 2. Requirements and compatibility

| Item | Requirement or useful preparation |
| --- | --- |
| Operating system | Windows 10 or Windows 11 |
| Architecture | x64 |
| Installation | The release EXE includes an offline Microsoft WebView2 runtime installer. |
| Connection information | A supported server profile, subscription or required provider account |
| Administrator access | Required for Full Tunnel and changes to adapter DNS |
| Optional preparation | Keep a private copy of important profiles before upgrading. |

The normal desktop workflow includes Windows proxy and manual proxy modes. Full Tunnel adds Wintun-based traffic capture. A working internet path or reachable tunnel service is still needed. Corporate device restrictions, endpoint security and network policies can affect installation and networking.

<a name="installation"></a>

## 3. Download and installation

1. Open the [2.4.0 release](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/tag/v2.4.0) and download **REVO-Setup-2.4.0.exe**.
2. Download the small **SHA256SUMS.txt** from the same release if you want to check the file.
3. Compare the installer’s SHA-256 with its matching entry in that text file.
4. Run the installer and follow the Windows prompts.
5. Start REVO and continue to the quick-start section.

### Check the download in PowerShell

Open PowerShell in the folder that contains the installer and run the following command. Compare the displayed hash without regard to letter case.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\REVO-Setup-2.4.0.exe'
```

**The REVO installer is unsigned.** Windows may identify an unknown publisher or show a reputation warning. A matching checksum helps confirm that the downloaded file matches the published value. It does not substitute for a publisher signature or an independent review of the software. Decide whether you trust the release before allowing installation. Avoid disabling system-wide security controls.

The installer includes WebView2 installation files for offline runtime setup. Microsoft’s signature on its own files is separate from the REVO installer. The application still needs network access for subscriptions and connections.

GitHub’s automatically generated **Source code** archives contain the public repository contents. The installable application is the EXE attached to the release. See the update section before replacing an existing installation.

<a name="quick-start"></a>

## 4. Your first connection

You can complete the first setup with a supported link or configuration file. Keep advanced settings at their defaults for this first test.

1. **Add a profile.** Open **Servers → Add server** and paste a complete share link or choose a supported configuration file. If you have a subscription URL, add it under **Subscriptions** and update the list.
2. **Choose the server.** Select the imported entry in **Servers**.
3. **Choose the mode.** Open **Connection**. Windows proxy is useful for applications that follow Windows proxy settings. Choose Full Tunnel when you need its wider traffic handling and can grant administrator access.
4. **Connect.** Press **Connect** and wait for the state to settle.
5. **Check the route.** Open a small page in an application covered by the selected mode. Use **Test real delay** to measure the current path.
6. **Disconnect when finished.** Use REVO’s Disconnect control so the app can clean up the connection.

If the app is connected but one application cannot browse, first check whether that application follows the selected proxy mode. In manual mode, configure the application with the local address and port shown by REVO. Read the connection-mode table before changing the profile.

<a href="screenshots/2.4.0/servers-en.png"><img src="screenshots/2.4.0/servers-en.png" alt="Server list" width="920"></a>

*Server list*

<a name="everyday"></a>

## 5. Everyday use and connection tests

### Find and select a server

Use the server list to choose the profile for your next connection. A descriptive name helps you distinguish similar entries. Search and favourites are useful when a subscription contains many profiles. Selecting an entry and starting a connection are separate actions, so check the name shown on the connection screen.

When replacing an active profile, reconnect so the running core receives the new settings. The same advice applies after changing a server that is used inside a saved chain. Keep a known working profile while trying a replacement.

### Understand the information on screen

| Information | How to read it |
| --- | --- |
| Selected server | The profile chosen in the interface. Check the active connection after switching. |
| Connected state | The app has started its connection path. Test the application or destination you actually need. |
| Real delay | The time taken by a request through the tested path to a test destination. |
| Upload and download speed | Recent transfer activity for the connection. An idle connection can show zero. |
| Session traffic | Accumulated transfer counters for the session where available. |

### Test with a purpose

Begin with one candidate server. If needed, test a small selection or use the available batch/best-server controls. A test creates network traffic. Repeating a full subscription test unnecessarily increases requests, bandwidth and work for the device. Compare results using the same network and test destination.

The home screen and server list share the real-delay result for the current active session. A measurement belongs to its server, route and test time. An old timeout is not proof that a newly established connection is unusable. Check a fresh result before changing a working configuration.

<a name="modes"></a>

## 6. Choose a connection mode

| Mode | Coverage and typical use · Important detail |
| --- | --- |
| Windows proxy | Browsers and applications that honour Windows system proxy settings · Applications that manage their own networking may need separate setup. |
| Manual proxy | Applications explicitly configured for REVO’s local HTTP or SOCKS listener · Use the corresponding local port shown in REVO. |
| Full Tunnel | Wintun-based capture for traffic handled by the configured tunnel routes · Windows requests administrator access. Review DNS and IPv6 separately. |

### Windows proxy

Choose this mode when your applications support the operating system’s proxy settings. It is a convenient starting point for browsing. If an application ignores those settings, configure its proxy explicitly or evaluate Full Tunnel for your use case.

### Manual proxy

Connect REVO, then set the application’s proxy host to `127.0.0.1` and use the matching HTTP or SOCKS port from REVO. Keep other applications unchanged when you only want this particular application to use the proxy.

### Full Tunnel

Full Tunnel uses a virtual network adapter and route handling. Grant administrator access when Windows requests it. Other VPNs, custom routes, security software and adapter restrictions can interfere with traffic capture. After a change to tunnel or network settings, reconnect and check the actual destination.

Full Tunnel alone does not guarantee that DNS uses the tunnel. Routing presets, direct exceptions, IPv6 settings and the active core configuration also influence the resulting path.

<a name="imports"></a>

## 7. Add and organize servers

Use **Servers → Add server** for server data and the **Subscriptions** screen for a subscription URL. Keep the original data private so you can restore a profile if an edit fails.

| What you received | Where to start |
| --- | --- |
| A supported share link | Paste the complete link in Add server. |
| A supported configuration file | Use the file import control in Add server. |
| A complete Xray JSON configuration | Choose Advanced → Xray → Xray JSON → Add from file. |
| An `aether://` link | Import the link, then inspect the saved Aether profile if needed. |
| A subscription URL | Add it under Subscriptions and update it. |
| A host, port and credentials for a proxy | Create SOCKS5 or HTTP CONNECT under Advanced. |
| DNS tunnel fields from an operator | Choose the matching tunnel family under Advanced. |

After import, check the saved name and protocol before connecting. A file extension alone does not establish that its contents are supported. Avoid editing credentials, UUIDs, keys or encoded sections merely to make a link look shorter.

<a href="screenshots/2.4.0/advanced-en.png"><img src="screenshots/2.4.0/advanced-en.png" alt="Profile family selection in Advanced" width="920"></a>

*Profile family selection in Advanced*

<a name="subscriptions"></a>

## 8. Manage subscriptions

A subscription lets a provider update a collection of profiles through one URL. Open **Subscriptions**, add a recognisable name and the subscription URL, then update that subscription. After the list is retrieved, choose a usable entry in **Servers**.

1. Copy the complete URL from a provider you trust.
2. Keep query parameters and tokens intact. They may identify your account.
3. Refresh when you need a changed list or when the provider asks you to.
4. Recheck the selected server after a list update. A provider can rename, remove or replace entries.
5. Keep any important personal configuration separately before making large changes.

If updating fails, confirm that the URL is still valid, your subscription has not expired and the subscription host is reachable on the current network. Some providers require an existing usable connection before their list can be downloaded. Avoid repeatedly refreshing a URL that returns the same error.

**Protect the entire subscription URL.** It can contain a reusable access token. Redact it in public screenshots, issue reports and logs. A QR code containing the URL needs the same care.

<a name="protocols"></a>

## 9. Manual profiles and complete Xray JSON

Open **Add server → Advanced** when you need to create a profile yourself. Start from the provider’s settings. A protocol name alone is not enough to reconstruct a working server configuration.

| Profile family | What it is used for · Information to prepare |
| --- | --- |
| Xray | VLESS, VMess, Trojan, Shadowsocks, WireGuard or a complete JSON configuration · Provider address, port, authentication and matching transport/security details |
| Aether | Aether connection modes and its conditional transport options · A valid share link or the settings for the intended mode |
| DNS tunnels | MasterDNS, CottenDNS, Soar and CottenMax · Matching tunnel type, domain, resolvers and any required secret or public key |
| SOCKS5 | An upstream SOCKS proxy saved as a server · Host, port and optional username/password |
| HTTP CONNECT | An upstream HTTP CONNECT proxy saved as a server · Host, port and optional username/password |
| Firefox VPN | Provider-backed account and exit-country workflow · Valid provider access and an available account |
| Proxy Chain | A saved route through two existing compatible servers · A different entry and exit profile |

### Manually configuring Xray

Fill the fields supplied for the selected protocol. Keep the server address, authentication, encryption/security mode and transport aligned. If the provider specifies a TLS name, fingerprint, path or other transport parameter, preserve it exactly. A hostname used for TLS and an IP address used to reach a server may serve different roles.

Avoid combining values from unrelated profiles. A successful TCP connection to a port does not establish that authentication or the application protocol is correct. When possible, import the provider’s complete share link before attempting a manual reconstruction.

### Importing a complete Xray JSON file

1. Open **Add server → Advanced → Xray → Xray JSON**.
2. Choose **Add from file** and select the configuration.
3. Review the content, give the profile a useful name and save it.
4. Select the saved profile and reconnect.

The JSON editor supports UTF-8 and UTF-16 files that include a byte order mark. Cancelling the file picker keeps text that was already in the editor. The file must contain valid JSON in a form supported by the bundled Xray core. A share-link list or subscription URL is a different input format.

Complete configurations can carry their own DNS, routing and outbound settings. Review their contents before importing them and check their interaction with global options. Keep the original file so you can restore it after experimentation.

<a href="screenshots/2.4.0/json-en.png"><img src="screenshots/2.4.0/json-en.png" alt="Importing a complete JSON configuration" width="920"></a>

*Importing a complete JSON configuration*

<a name="aether"></a>

## 10. Aether and country selection

Aether has its own profile editor under **Add server → Advanced → Aether**. You can import an `aether://` link or build a profile in the form. Available groups change with the selected protocol and transport, so a hidden option may belong to another mode.

### Start with a small configuration

1. Import a trusted Aether link or choose the intended protocol.
2. Leave endpoints empty when you want automatic endpoint selection.
3. Keep optional transport modifications at their defaults initially.
4. Save, connect and test a small request.
5. Change one setting at a time if your network needs a different path.

### Protocol and transport groups

The editor exposes WireGuard and MASQUE modes, the supported two-stage variants and WireGuard over MASQUE. MASQUE settings include the transport choices available for the selected mode, including HTTP/2 and HTTP/3. Fields for outer and inner endpoints appear for the relevant two-stage modes.

Additional groups cover IP version, DNS, endpoint scanning, performance, packet noise, QUIC opener, TLS fingerprint, HTTP/2 TLS fragmentation and ECH. These are mode-dependent controls. Enter values that match the intended service and current network. Enabling every switch can create an unusable combination or increase overhead.

### Exit-country selection

Search the country list using an English name, a Persian name or a country code. You can select several countries. **Only** limits the requested selection to those countries, while **Exclude** avoids the selected countries. Clear the selection for automatic choice.

An exit preference is subject to the availability and behaviour of the underlying service. It does not establish a guaranteed city, latency, residential address or IP reputation.

### Tor and Psiphon

Conditional groups provide Tor and Psiphon modes, bridge and relay settings, Psiphon region, tactics, bundled lists and CDN-related options. The available placement choices include before Aether, after Aether and an only mode. The editor validates supported combinations. When Tor and Psiphon are combined, the supported arrangement uses one before and one after Aether. Reverse mode uses HTTP/2 where required.

Leave custom bridges, CDN addresses, SNI, ECH resolvers and FinalMask JSON unchanged unless you know the required values. These fields can affect connectivity, data use and the parties involved in a connection. Test the basic profile again after substantial changes.

<a href="screenshots/2.4.0/countries-en.png"><img src="screenshots/2.4.0/countries-en.png" alt="Aether country selection" width="920"></a>

*Aether country selection*

<a name="dns-tunnels"></a>

## 11. MasterDNS, CottenDNS, Soar and CottenMax

The DNS tunnel picker contains four independent entries. Choose the same family as your server.

| Entry | Setup focus |
| --- | --- |
| MasterDNS | Use the matching server domain, authentication and resolver configuration. |
| CottenDNS | Check the tunnel domain, resolver list and supported transport options. |
| Soar | Review the domain, any supplied server public key and the TCP mode supported by the server. |
| CottenMax | Use values intended for CottenMax and review resolver-selection behaviour. |

### Configure a tunnel

1. Obtain the tunnel domain and access information from the operator.
2. Open the correct DNS tunnel entry in **Add server → Advanced**.
3. Enter the domain without an unrelated web-page path.
4. Add the resolver addresses and the required authentication fields.
5. Select a transport or TCP mode compatible with that server.
6. Save the profile and test it on the network where you intend to use it.

Soar offers Automatic, UDP only, UDP + TCP and TCP only modes. A mode must be supported by both the network path and server. A resolver that handles ordinary DNS successfully may still restrict the query patterns or payloads a tunnel needs.

### Automatic resolver selection

Where offered, automatic selection can prefer working paths from your list and use public DNS fallbacks. If you need a controlled test or must restrict which resolvers are contacted, turn off automatic selection and test one known resolver. A resolver change can affect reliability, latency and the organisations that receive DNS traffic.

### A tunnel and DNS settings have separate jobs

A DNS tunnel is a server connection method. DNS resolution settings control how names become addresses. DNS Changer selects another DNS path for the system or VPN mechanism provided by the platform. Changing one does not automatically repair the others. For Soar problems, first check the chosen tunnel family, domain, supplied public key, resolver and TCP mode.

<a name="proxies"></a>

## 12. SOCKS5, HTTP CONNECT and Firefox VPN

### Save an upstream SOCKS5 or HTTP proxy

Open **Add server → Advanced** and choose **SOCKS5** or **HTTP CONNECT**. Enter the upstream host and port. If the operator requires authentication, add the username and password, save the profile and select it as a server.

The upstream address identifies the remote proxy. The local proxy address shown by REVO is the address your own application connects to. For a same-device application this is normally the loopback address `127.0.0.1` and the matching local port shown in settings. Use the HTTP port for an HTTP proxy setting and the SOCKS port for a SOCKS setting.

Proxy authentication does not by itself encrypt the transport to the proxy. Plain HTTP can reveal proxy credentials to the network. Use a trusted path and a service appropriate for the sensitivity of your traffic. Support for UDP depends on the entire route and selected protocol.

### Firefox VPN profiles

Use the dedicated Firefox VPN workflow to manage an account and available countries, then select a saved provider profile. Access depends on a valid account, the provider’s availability and the current network. Keep account and authentication details private.

The presence of a provider name or a bundled helper does not imply endorsement or include a provider subscription. When this profile is used in a two-hop chain, it can be the entry hop.

<a name="chain"></a>

## 13. Build a two-hop proxy chain

A two-hop chain connects through an entry server and then uses a second server as the exit. Save and test both profiles first.

```text
Your app → REVO → entry server → exit server → destination
```

1. Open **Add server → Advanced → Proxy Chain**.
2. Choose the **entry server** from your saved profiles.
3. Choose a different **exit server**. Search the lists if necessary.
4. Name and save the chain.
5. Select the chain in **Servers**, reconnect and test the final destination.

DNS tunnels and Firefox VPN are supported as entry-only choices. The picker limits exit choices accordingly. Chains use existing server profiles, so retain both underlying entries. After changing either profile, reconnect the chain.

Every hop must be reachable from the previous one. Test each profile alone before diagnosing the combined route, then check that the exit is reachable through the entry. UDP and transport compatibility remain dependent on the route. A chain can increase latency and resource use. It does not provide a universal anonymity guarantee.

<a name="dns"></a>

## 14. DNS settings and resolver behaviour

REVO has several DNS-related controls. Identify which layer you are changing before troubleshooting.

| Feature | Role |
| --- | --- |
| Core/profile DNS | Name resolution used by the active core or complete configuration |
| Routing domain resolution | When routing evaluates hostnames as IP addresses |
| DNS tunnel profile | A connection to a matching DNS tunnel server |
| DNS Changer | Changes DNS on the selected Windows adapter |

DNS Changer requires administrator access because it changes adapter settings. Review the selected adapter and the intended DNS addresses before applying a change. Retain the previous adapter configuration if you need to restore a manually assigned DNS setup.

If names fail while direct IP access works, inspect the resolver configuration and any relevant routing rules. If every connection fails, begin with the server and mode checks. A different DNS address cannot make an expired account valid or correct a mismatched transport.

When using Full Tunnel, review the effective DNS path explicitly. System DNS, browser-managed encrypted DNS and DNS inside a full Xray JSON profile can have separate settings. Test with the actual applications you use.

<a name="routing"></a>

## 15. Routing presets and Direct Iran

Open **Advanced → Routing rules**. Choose a built-in preset before adding custom rules.

| Preset | Intended behaviour |
| --- | --- |
| Direct local addresses | Keep local-address destinations on the direct path. |
| Direct local and LAN | Use the wider local/LAN bypass preset. |
| Direct Iran | Bypass local addresses, .ir domains and entries in the bundled Iranian domain/IP lists. |
| Block ads | Apply the bundled ad-blocking preset. Coverage follows the available list. |
| Everything through the server | Use the server as the preset route for handled traffic. |

### Example setup for Iranian sites

1. Select **Direct Iran** under Built-in routing.
2. Leave **Domain resolution** on **Automatic** for the first test.
3. Review any existing custom rules and their priority.
4. Choose **Save as profile** if you want to reuse the setup.
5. Click **Save & apply** and reconnect when the app marks the change as requiring it.
6. Test an intended direct destination and another destination that should use the server.

The preset includes local destinations, .ir domains and bundled Iranian domain/IP lists. Other handled traffic follows the server unless a higher-priority rule changes the result. Lists may miss a site or classify a shared hosting address more broadly than you intended. Add narrow exceptions after checking the destination.

> Direct routing exposes your normal public IP to the destination. Choose it deliberately for the sites you want to bypass.

<a href="screenshots/2.4.0/routing-en.png"><img src="screenshots/2.4.0/routing-en.png" alt="Routing settings" width="920"></a>

*Routing settings*

<a name="routing-detail"></a>

## 16. Custom rules and saved routing profiles

### How a custom rule is matched

Rules are evaluated from top to bottom. The first matching rule determines its action within the selected priority order. A rule with several populated condition fields requires all of those conditions to match. Keep rules narrow and give them descriptive names.

| Condition | Purpose |
| --- | --- |
| Domains | Match hostnames and supported domain patterns. |
| Destination IPs | Match a destination address or CIDR range. |
| Destination ports | Restrict a rule to a service port or supported port range. |
| Protocols | Match a recognised application protocol when available. |
| Network | Restrict to TCP or UDP as appropriate. |
| Source IPs | Match the client-side address seen by the core. |
| Source ports | Match the originating port seen by the core. |

The available actions are **Proxy**, **Direct** and **Block**. You can enable or disable rules, edit them, change their order and delete them. Up to **256 custom rules** and **32 saved routing profiles** are supported.

### Practical examples

These reserved example domains illustrate the fields. Replace them with destinations you actually intend to match.

| Goal | Example domain condition · Action |
| --- | --- |
| Use the server for one host | `full:service.example.org` · Proxy |
| Open an organisation domain directly | `domain:example.org` · Direct |
| Block one unwanted host | `full:ads.example.org` · Block |

To keep an exception above a broader preset, enable **Custom rules first** and place the specific rule before wider custom rules. A block rule can prevent pages or applications from working. Disable it temporarily when diagnosing a matching destination.

### Domain resolution for routing

| Choice | Behaviour |
| --- | --- |
| Automatic | Use the app’s choice for the selected routing setup. A sensible starting point. |
| `AsIs` | Keep the hostname for routing evaluation without resolving solely for an IP rule. |
| `IPIfNonMatch` | Resolve a name if the preceding domain-based evaluation has no match. |
| `IPOnDemand` | Resolve when an IP-based rule requires an address. |

Resolution strategy, domain sniffing, full JSON configurations and the information supplied by an application can affect which conditions are available. Use **Automatic** initially and test the actual destination after changing the strategy.

### Save reusable routing profiles

A routing profile stores the preset, custom-rule priority, domain resolution strategy and ordered rules. Save your working setup before experimenting. Loading a profile replaces the current routing configuration, so review the result before applying it. A saved routing profile controls destination handling. Server selection is managed separately.

Windows also provides routing-rule import and export. Review imported rules before applying them, especially direct routes, broad domain patterns and blocks. Keep a private export of a working ruleset if it contains information about your network. Finish with **Save & apply** and reconnect when requested.

<a name="multi"></a>

## 17. Use several local proxies

Multi-proxy gives selected servers their own local SOCKS and HTTP port pairs. This lets different applications use different saved servers concurrently. The Windows implementation serves the selected entries through one Xray process, with any required supporting cores depending on the profile types.

1. Save the server profiles you want to expose.
2. Open **Multi-proxy** and select up to **20 servers**.
3. Choose non-overlapping starting SOCKS and HTTP port ranges.
4. Save and start the intended setup.
5. Give each application the port pair associated with its chosen server.

Ports increment by one in saved selection order. As an illustration, SOCKS start `21080` and HTTP start `22080` would assign the first entry `21080` / `22080` and the next `21081` / `22081`, if those ports are free. Check the actual displayed assignments.

Multi-proxy makes several local endpoints available. A chain sends one route through two servers in sequence. Choose the feature that matches the way you want applications to connect. More active servers and helper cores can consume additional memory, CPU and network traffic.

<a name="network"></a>

## 18. Advanced network settings and LAN sharing

### Tunnel controls

Advanced settings include TUN MTU, IPv6 capture and automatic route installation. The MTU range is **1280–9000** and **1500** is the initial recommendation shown in the interface. If small requests work while larger pages stall, make a controlled MTU change and retest. Raising MTU indiscriminately can worsen compatibility.

Review the active Xray configuration when changing TUN options. The available controls and core-specific limitations shown by REVO apply to this package. Keep automatic route installation enabled for a normal first setup unless you are deliberately maintaining the routes yourself.

### Network binding

Interface and source-IP binding can restrict which local network path is used. A stale binding can stop working after Wi-Fi changes, adapter removal or address reassignment. Clear an intentional binding temporarily when diagnosing a connection on a new network.

### LAN sharing

LAN sharing makes the local proxy available to other devices that can reach your computer. Use a trusted network and configure the available username/password enforcement. Other devices need the computer’s reachable LAN address and the relevant exposed port.

Review Windows Firewall permissions and avoid public network exposure. A port made reachable beyond your intended network can let other people use your connection. Turn off sharing when it is no longer required.

<a name="performance"></a>

## 19. CPU, memory, battery and data use

### Keep background work proportionate

- Test a few useful servers and keep the result while that session is relevant.
- Avoid repeated batch tests and subscription refreshes on metered connections.
- Use a small, trusted HTTP/HTTPS real-delay destination. A large response costs more data.
- Reduce unnecessary speed/statistics displays when you do not need continuous updates.
- Close unused helper-backed connections and keep the number of multi-proxy selections appropriate to your use.

### Real-delay settings

Windows supports a configurable test URL, timeout **400–30000 ms**, test concurrency **1–2** and status interval **1000–10000 ms**. Longer status intervals reduce update frequency. A longer timeout can accommodate slow paths while also making failures take longer to report.

The real-delay probe makes two GET requests and uses the lower result, reusing a connection where possible. Core startup time is excluded. Use a small endpoint because the request downloads content. This is a latency measurement and does not establish sustained download throughput.

Actual CPU, memory and power use depend on the active core, traffic, transports, number of active profiles and device. Aether modes, additional helpers, Full Tunnel and chains can change the cost. No fixed RAM or CPU increase applies to every system.

<a name="privacy"></a>

## 20. Privacy, credentials and trust

### Know the route you have chosen

- A **Direct** rule sends matching traffic through the normal network path. The destination can see your regular public IP.
- A **Proxy** rule uses the configured server path. Its protection depends on the chosen protocols, provider and destination encryption.
- A **Block** rule prevents the matched connection. Broad blocking can break essential application requests.
- A local proxy changes traffic only for applications that use it. Check the active mode before assuming device-wide coverage.
- DNS handling needs its own review. Selecting a country or receiving a low delay does not prove DNS privacy.

### Treat configurations as credentials

Share links, JSON files, subscription URLs, QR images, account tokens, private keys, passwords and diagnostic output can reveal access information. Import profiles from people or services you trust and inspect complete configurations when possible. Keep backups private. Remove sensitive values before sharing screenshots.

### Understand the trust involved

REVO is distributed as a closed-source application. This public repository hosts product documentation, screenshots, third-party notices and release downloads. The independent components retain their own licenses and applicable source-distribution obligations. See [THIRD-PARTY.md](THIRD-PARTY.md) for the component notices and source package.

No connection mode establishes a universal guarantee of anonymity, permanent availability, a particular speed or a particular provider’s acceptance of an exit IP. Assess the selected service and route for your needs.

<a name="troubleshooting"></a>

## 21. Troubleshooting step by step

### Work through the smallest reproducible case

1. Keep a copy of the original working profile.
2. Use one server, ordinary routing and a small test request.
3. Check the device clock, network access and provider/account validity.
4. Confirm that the correct server is selected and reconnect after edits.
5. Change one setting, test once and record the outcome.
6. Add routing exceptions, a chain or multiple proxies after the basic connection works.

| Symptom | Useful checks |
| --- | --- |
| A link cannot be imported | Check that it is complete, is a supported format and contains no added explanatory text. Put subscription URLs in Subscriptions. |
| Xray JSON is rejected | Check JSON syntax, file encoding and compatibility with the bundled core. Keep complete configuration files separate from lists of share links. |
| Connected, but a test times out | Test your real destination, confirm the test URL is reachable and review the timeout. A blocked test endpoint can affect the result. |
| Home and server-list results seem different | Run a fresh real-delay test for the active server and session. Reconnect after editing a profile. |
| Soar will not connect | Check tunnel family, domain, supplied public key, resolver and TCP mode. Try one resolver with automatic selection off. |
| Aether fails | Return to a basic imported profile, use automatic endpoints and remove recent optional changes. Check platform compatibility. |
| A chain fails | Test each hop alone, verify the order, then check exit reachability through the entry. |
| A site opens with the wrong route | Review the preset, rule order, Custom rules first, domain resolution and full-JSON settings. |
| A country choice is unavailable | Check the provider’s current exits and account access. Clear restrictive Aether selections for an automatic test. |
| Local proxy connection is refused | Confirm REVO is connected, the app uses the correct HTTP/SOCKS port and another program has not taken that port. |

Avoid posting complete diagnostic output before reviewing it for credentials, addresses and personal information.

### Windows-specific checks

| Symptom | Next step |
| --- | --- |
| Full Tunnel cannot start | Check the administrator prompt, virtual adapter access, other VPNs and firewall restrictions. |
| One app bypasses Windows proxy | Review that app’s proxy support. Configure its local proxy explicitly or evaluate Full Tunnel. |
| DNS Changer cannot apply | Confirm elevation and the intended network adapter. |
| A connection fails after changing networks | Check interface/source-IP binding, current adapter addresses and active routes. |
| Internet problems remain after closing a session | Disconnect in REVO. Review Windows proxy, adapter DNS and other VPN settings if the previous process ended unexpectedly. |
| Another device cannot reach a shared proxy | Check LAN sharing, authentication, LAN address, port and Windows Firewall. |

Use a controlled comparison before changing firewall rules or security software. Avoid globally disabling protection as a routine troubleshooting step.

<a name="faq"></a>

## 22. Frequently asked questions

<details>
<summary>Do I need to understand every advanced option?</summary>

Start with a trusted share link and the quick-start steps. Manual transports, custom routing and multi-hop settings are useful when you have a specific requirement. Keep a working baseline before changing them.

</details>

<details>
<summary>Does REVO provide a server or a subscription?</summary>

The app manages supported connection profiles. Obtain the required profile or account access from your chosen provider. A protocol being available in the editor does not include a working remote service.

</details>

<details>
<summary>Is the lowest real-delay value always the best server?</summary>

Real delay measures one request path to one destination. Stability, throughput, packet loss, service limits and the destinations you use also matter. Compare a few suitable profiles on the same network.

</details>

<details>
<summary>Does Direct Iran cover every Iranian website?</summary>

It uses local destinations, .ir domains and the bundled domain/IP lists. Hosting arrangements and lists change, so coverage can be incomplete. Add a specific exception after verifying the intended destination. Direct traffic exposes your regular public IP to that destination.

</details>

<details>
<summary>Can DNS Changer replace a DNS tunnel profile?</summary>

Each feature has a separate role. DNS Changer changes DNS handling. A DNS tunnel profile establishes a connection using a matching tunnel server. Choose the feature that fits the task and review the platform-specific DNS section.

</details>

<details>
<summary>Can I use several servers at once?</summary>

Multi-proxy assigns different local ports to selected servers. A Proxy Chain creates a route through an entry and an exit. Read both sections before choosing a setup and consider the additional resource use.

</details>

<details>
<summary>Will an exit country guarantee access to a particular service?</summary>

The selected provider’s available exits and the destination’s policies decide availability. Services can also consider account region, IP reputation, DNS and other signals. A country preference provides no universal access guarantee.

</details>

<details>
<summary>Why is this GitHub repository small compared with the installer?</summary>

The repository contains public documentation and assets. Download the platform installer from Releases. The application includes runtime components, while the component-source ZIP serves the separate source and license information described in THIRD-PARTY.md.

</details>

<a name="updates"></a>

## 23. Updating and preserving your setup

Download updates from this repository’s [Releases](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases). Read the release notes, verify the matching checksum and keep a private copy of important configurations before updating. Disconnect and exit the running app before installing a replacement.

Keep the previous installer until the replacement works on your device. Check the active profile, mode, routing and DNS after an update. Uninstalling or removing application data can remove local settings, so preserve important information first.

The release contains the application installer, its checksum list and a component-source archive. The component-source archive is available for the purposes described in [THIRD-PARTY.md](THIRD-PARTY.md). The installer is sufficient for normal installation.

<a name="reference"></a>

## 24. Version and component reference

This guide describes the features and limits of **2.4.0**. Read the matching release notes when you move to a later release.

| Item | Version or status |
| --- | --- |
| REVO | 2.4.0 |
| Platform | Windows 10/11 x64 |
| Xray | 26.12.22 |
| Aether | 2.5.4 |
| Soar | 0.2.6 |
| REVO application source | Closed source |
| Independent component notices | [THIRD-PARTY.md](THIRD-PARTY.md) |
| Changes in this release | [RELEASE-NOTES-2.4.0.md](RELEASE-NOTES-2.4.0.md) |

The current installer has no publisher signature and includes files for offline WebView2 runtime setup.

A core version is one part of compatibility. The configuration, transport, DNS settings, network route and provider availability also affect the result. The independent component-source archive does not make the proprietary REVO interface or application source public.

<a name="glossary"></a>

## 25. Glossary

| Term | Meaning in this guide |
| --- | --- |
| Profile / config | Saved connection information for a server or a chain. |
| Subscription | A URL that supplies a managed collection of profiles. |
| Core | The underlying program handling a connection protocol. |
| Local proxy | An HTTP or SOCKS listener that an application can connect to on the device. |
| Upstream proxy | A remote proxy used as part of the outgoing route. |
| Entry / exit | The first and final servers in a two-hop chain. |
| Resolver | A service that answers DNS queries. |
| Routing rule | A condition and an action deciding how matching traffic is handled. |
| CIDR | A notation for an IP network range, such as `192.168.0.0/16`. |
| MTU | Maximum packet size on an interface. Affects compatibility and overhead. |
| SNI | A server name used during a TLS handshake. |
| Fingerprint | A selectable TLS client behaviour where supported. |
| Real delay | Timing of a request through a tested connection path. |
| SHA-256 | A file checksum used to compare a download with a published value. |

The examples in this guide use reserved domains and private/local addresses where possible. They are explanatory values and need to be replaced with your own intended configuration.

<a name="support"></a>

## 26. Get help and report an issue

Use this platform’s [Issues page](https://github.com/TANKDEMPS3Y/REVO-for-windows/issues) to report a problem. Search existing reports first so related evidence stays together. Ask the configuration provider about account access, quota and profile validity when those are involved.

A useful report includes the following information.

1. REVO version, operating system version and device architecture.
2. Connection mode and profile family, with credentials removed.
3. Short reproduction steps from opening the app to observing the failure.
4. The expected result and the result you actually observed.
5. Whether it happens on Wi-Fi, mobile data or both, and whether a simpler known working profile succeeds.
6. A screenshot or short relevant error excerpt after removing private information.

**Before posting publicly**, remove subscription URLs, passwords, tokens, private keys, real QR codes, account details and addresses you want to keep private. Use invented values for examples. A public issue is unsuitable for a real configuration or personal backup.

See the [release notes](RELEASE-NOTES-2.4.0.md) for version changes, [third-party notices](THIRD-PARTY.md) for independent component terms and [Releases](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases) for application downloads.
