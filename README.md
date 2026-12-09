# Microsoft Defender for Identity 2.255.19347 Download for Windows (x64)

![version](https://img.shields.io/badge/version-2.255.19347-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-checksums%20only-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

Microsoft Defender for Identity is a sensor that runs beside Active Directory and reports authentication attacks to a cloud service, where they are correlated into detections.

<p align="center">
  <a href="https://learn.microsoft.com/en-us/defender-for-identity/deploy/install-sensor" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-Microsoft_Defender_for_Identity_2.255.19347_%C2%B7_SHA256SUMS-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download Microsoft Defender for Identity">
  </a>
</p>

| | |
|---|---|
| **Version** | 2.255.19347 |
| **OS** | Windows Server 2016 / 2019 / 2022 / 2025, Windows 11 (x64) |
| **License** | Commercial (Defender for Identity subscription) |
| **Size** | Delivered from the Defender portal (no public package) |
| **SHA-256** | Published with the release assets |

## Key Features

The sensor sits on a domain controller, or on an AD FS, AD CS or Entra Connect server, and listens to the authentication traffic that already crosses the machine. It parses NTLM and Kerberos requests, follows replication, and watches for the reconnaissance that precedes an attack: account enumeration, SMB session discovery, DNS lookups that map the domain.

Parsed events are signed with a certificate issued during onboarding and sent over TLS to the Microsoft cloud, where they are joined with signals from other workloads. A password sprayed against three domain controllers shows up as one campaign. A workstation that queries six servers in four minutes shows up as a lateral movement path.

Because the sensor reads traffic rather than endpoint telemetry, it covers domain controllers that never run a traditional agent, including read-only domain controllers and Server Core installations.

The working parts are:

- **Sensor service** (`Azure ATP Sensor`) — capture, parsing, certificate-based authentication to the cloud.
- **Onboarding package** — the installer plus the access key that binds the sensor to your workspace.
- **Detection pipeline** — cloud-side correlation of directory activity across all sensors in the workspace.
- **Health alerts** — a sensor that stops reporting, a certificate about to expire, a proxy that blocks the service endpoint.

One operational note: the sensor is versioned separately from the cloud service. A portal that offers new detections does not require a new sensor, and a sensor update does not change what the portal shows; the two timelines are independent.

## Works with

| | |
|---|---|
| **Operating system** | Windows Server 2016, 2019, 2022, 2025; Server Core supported |
| **Directory** | Active Directory Domain Services, AD FS, AD CS, Microsoft Entra Connect |
| **Runtime** | .NET Framework 4.7 or later (the package installs it if missing) |
| **Processor** | 2 cores, 6 GB RAM for a domain controller carrying up to 10,000 users |
| **Disk** | 10 GB free for the sensor and its local cache |
| **Network** | Outbound TLS 443 to the workspace endpoint; proxy with basic auth supported |
| **Rights** | Domain administrator or equivalent during installation |
| **Ports** | No inbound port is opened; the sensor dials out |

## Install

1. Open the Microsoft Defender portal, go to **Settings → Identities → Sensors** and choose **Download onboarding package**.
2. Copy the archive to the server that will host the sensor and unpack it. The folder holds `Azure ATP sensor Setup.exe` and a JSON file with the workspace details.
3. Run the setup as administrator. The wizard asks for the access key that the portal shows next to the download button.
4. Leave the service account as the default virtual service account unless your policy requires a group managed service account.
5. When the wizard finishes, return to the portal. The sensor appears in the list within a minute and moves from **Starting** to **Running**.
6. Install on every domain controller, or on the subset that sees the traffic you care about; one sensor per site is the minimum for coverage.

## Silent install

```cmd
"Azure ATP sensor Setup.exe" /quiet NetFrameworkCommandLineArguments="/q" AccessKey="<key>"
```

The silent install restarts the server when the .NET Framework installation demands it, and the Windows Installer `norestart` flag is not reliable here. Schedule it in a maintenance window. Logs land in `%localappdata%\Temp`.

## Verify the download

The package is built per workspace, so the hash differs between tenants. Compare the file you received with the value published in the release assets of this repository; when they differ, download the package again from the portal instead of running it.

```powershell
Get-FileHash .\installer.exe -Algorithm SHA256
```

## Troubleshooting

**Setup stops with 0x80070643.** The .NET Framework 4.7 installation failed and rolled the sensor back. Install the offline .NET package first, reboot, then run the sensor setup again.

**Sensor shows as Offline.** Check outbound access to the workspace endpoint. A proxy that terminates TLS breaks the certificate pinning; add the endpoint to the bypass list or configure the proxy during a silent install.

**Access key is rejected.** The key belongs to a different workspace, or it was regenerated after the package was downloaded. Download a fresh onboarding package.

**No detections after a week.** Confirm that the sensor sees traffic: the portal shows captured events per sensor. A sensor on a read-only domain controller sees replication only, which is expected.

## FAQ

**Does every domain controller need its own installer?**

Yes. The package is bound to the workspace, not to a machine, so the same archive can be reused, but the sensor has to be installed on each server you want to cover.

**Can the sensor run without Defender for Endpoint?**

Yes. Sensor v3.x activation without Defender for Endpoint is supported, including in government clouds since November 2026. The v2.x path documented here remains valid for Windows Server 2016.

**Does it work on Server Core?**

Yes, through the silent installation. The setup wizard needs a desktop, the command line does not.

**Is any inbound firewall port required?**

No. The sensor initiates the connection to the cloud service; nothing connects back to the domain controller.

Copy the onboarding package to the first domain controller, run the setup with the access key, and watch the sensor turn green in the portal before you move to the next one.
