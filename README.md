<div align="center">
  <img src="assets/revo-logo-256.png" alt="REVO logo" width="96" />
  <h1>REVO for Windows</h1>
  <p><strong>v2.4.0</strong> &nbsp;·&nbsp; Windows 10 / 11 &nbsp;·&nbsp; x64</p>
  <p><strong><a href="https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/download/v2.4.0/REVO-Setup-2.4.0.exe">Download EXE</a></strong> &nbsp;·&nbsp; <a href="https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/download/v2.4.0/SHA256SUMS.txt">SHA-256</a> &nbsp;·&nbsp; <a href="https://github.com/TANKDEMPS3Y/REVO-for-windows/releases">Releases</a></p>
  <p><a href="README.fa.md">راهنمای فارسی</a> &nbsp;·&nbsp; <a href="RELEASE-NOTES-2.4.0.md">Release notes</a> &nbsp;·&nbsp; <a href="https://github.com/TANKDEMPS3Y/REVO-for-android">Android</a></p>
</div>

Manage servers and subscriptions in one place. Compare connection times and choose which destinations open directly and which use the proxy.

<p align="center">
  <a href="screenshots/2.4.0/home-en.png"><img src="screenshots/2.4.0/home-en.png" alt="Connection screen with Manual proxy selected and a local 5 ms measurement" width="860" /></a>
</p>

## Install on Windows

1. Download [`REVO-Setup-2.4.0.exe`](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/download/v2.4.0/REVO-Setup-2.4.0.exe). The x64 installer includes Microsoft WebView2 for offline setup.
2. The installer **has no digital signature**. Windows may show an unknown publisher warning. In the download folder, run these two lines in PowerShell. Compare the SHA-256 result with the installer entry in [SHA256SUMS.txt](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/download/v2.4.0/SHA256SUMS.txt).

   ```powershell
   $file = 'REVO-Setup-2.4.0.exe'
   (Get-FileHash $file).Hash
   ```

3. Back up important profiles if you are upgrading. Run the installer for your Windows account.

## Choose a connection mode

| Mode | When to use it |
| --- | --- |
| **Windows proxy** | Route browsers and apps that follow the Windows proxy settings. |
| **Manual proxy** | Configure each app with the local SOCKS or HTTP address shown in REVO. |
| **Full Tunnel** | Use the Wintun adapter for device traffic. Windows asks for administrator access. |

Changing adapter DNS also needs administrator access. Full Tunnel alone does not guarantee that DNS requests follow the tunnel. Review your DNS settings separately.

## Connect your first server

1. In **Servers**, click **Add server** and paste a link or choose a configuration file. To subscribe to a provider’s list, open **Subscriptions** and add the subscription URL there.
2. Select a saved server. Open **Connection**, choose the connection mode and press **Connect**.
3. Choose **Test real delay**. In 2.4.0, the home screen and **Servers** use the same result for the active connection. An earlier failure cannot replace a successful measurement from this session.

<p align="center">
  <a href="screenshots/2.4.0/servers-en.png"><img src="screenshots/2.4.0/servers-en.png" alt="Server list with the same 5 ms result" width="48%" /></a>
  <a href="screenshots/2.4.0/advanced-en.png"><img src="screenshots/2.4.0/advanced-en.png" alt="Advanced server types and four DNS tunnels" width="48%" /></a>
</p>

The home screen and server list both show **5 ms** from one local test. Your result depends on the network, the selected route and the test destination.

## Add a server manually

Open **Add server → Advanced** and pick a protocol.

- **Xray** includes VLESS, VMess, Trojan, Shadowsocks, WireGuard and JSON. In **Xray → Xray JSON**, choose **Add from file**. The editor accepts UTF-8 and UTF-16 with a byte order mark. Cancelling keeps the text you already entered.
- **Aether** accepts an `aether://` link or a manual profile. Find exit countries by their English or Persian names or by country code. Select several to limit exits, switch to exclude mode to avoid them, or clear the list for automatic selection.
- **DNS tunnels** have separate entries for MasterDNS, CottenDNS, Soar and CottenMax. Use the domain, resolver addresses and any required key from your provider.
- **SOCKS5 and HTTP CONNECT** can be saved as servers with optional authentication. Plain HTTP can expose credentials on the network.
- **Firefox VPN** has its own setup screen. Access depends on the provider and your account.

<p align="center">
  <a href="screenshots/2.4.0/json-en.png"><img src="screenshots/2.4.0/json-en.png" alt="Add from file in the Xray JSON editor" width="48%" /></a>
  <a href="screenshots/2.4.0/countries-en.png"><img src="screenshots/2.4.0/countries-en.png" alt="Two countries selected in the Aether exit list" width="48%" /></a>
</p>

## Set up a two-hop connection

Save two compatible servers first. Open **Add server → Advanced → Proxy Chain**, choose the entry server and a different exit server, then save. Select the chain in **Servers**. DNS tunnels and Firefox VPN can only be the entry. Test each hop separately if the chain fails.

## Send Iranian sites directly

Open **Advanced → Routing rules → Built-in routing** and select **Direct Iran**. Leave **Domain resolution** on **Automatic**. Local addresses, `.ir` domains and destinations matching the bundled Iranian domain or IP lists use the direct route. Other traffic follows your server unless a higher-priority rule applies.

Add exceptions under **Custom rules**. Enable **Custom rules first** to give them priority. Choose **Save as profile** to reuse the configuration. Click **Save & apply** and reconnect if prompted.

> A direct connection exposes your regular public IP to the destination. Matching depends on the available domain and IP lists.

<p align="center">
  <a href="screenshots/2.4.0/routing-en.png"><img src="screenshots/2.4.0/routing-en.png" alt="A saved Direct Iran profile in Routing rules" width="720" /></a>
</p>

## If a test fails

- Check the server, subscription expiry, test destination and timeout. Reconnect after editing an active server or either hop of a chain.
- For Soar, confirm the domain and public key. Try one known resolver with automatic selection disabled and use a transport supported by your server. DNS Changer edits adapter DNS separately from the proxy.
- When [reporting an issue](https://github.com/TANKDEMPS3Y/REVO-for-windows/issues), include your OS and app versions and the steps to reproduce it. Remove account details, subscription links, keys, server addresses and credentials from screenshots and logs.

---

REVO is closed-source. This repository hosts documentation, screenshots and [binary releases](https://github.com/TANKDEMPS3Y/REVO-for-windows/releases/tag/v2.4.0). Independent components retain their own licenses. See [third-party notices and source downloads](THIRD-PARTY.md).
