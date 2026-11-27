# CyberPet downloads

CyberPet is a little alien that lives on your Windows desktop and looks after your PC. It
checks the files you download or drop on it, the links you open in your browser and the USB
drives you plug in, and tells you straight away if something looks dangerous.

**[Download CyberPet](https://github.com/sincerity21/cyberpet-releases/releases/latest/download/CyberPetSetup.exe)**
(`CyberPetSetup.exe`, always the newest version) · [All releases](https://github.com/sincerity21/cyberpet-releases/releases) ·
[What's new](https://cyberpet.my/changelog) · [cyberpet.my](https://cyberpet.my)

This repository only hosts the installers. CyberPet's source code isn't public yet.

## Requirements

- Windows 10 or 11, 64-bit
- Internet access for link checks and the threat lists (they update themselves)
- Optional: ClamAV, which the installer can set up (about 500 MB). On most PCs CyberPet scans
  files with Windows Defender instead.

## Installing

1. Download [`CyberPetSetup.exe`](https://github.com/sincerity21/cyberpet-releases/releases/latest/download/CyberPetSetup.exe),
   which is always the newest version. Older versions are on the [releases](https://github.com/sincerity21/cyberpet-releases/releases) page.
2. Run it. The installer isn't code-signed yet, so Windows may say **Windows protected your
   PC**: click **More info**, then **Run anyway**. Your browser may also say the file isn't
   commonly downloaded; choose to keep it.
3. Setup asks for admin once (for ClamAV's Windows service), installs CyberPet just for you,
   and starts it.

Updating: run the newer installer over the old one; your settings, scan history and
Quarantine are kept.

## Checking the download

Each release lists the installer's SHA-256 (also in `SHA256SUMS.txt`). In PowerShell:

```powershell
Get-FileHash .\CyberPetSetup.exe -Algorithm SHA256
```

The result should match the release's checksum.

## Credits

CyberPet scans files with [Microsoft Defender](https://learn.microsoft.com/defender-endpoint/microsoft-defender-antivirus-windows)
(built into Windows) and, optionally, [ClamAV](https://www.clamav.net) by Cisco Talos, and
checks files and links with [VirusTotal](https://www.virustotal.com) when you add your free
VirusTotal API key.

Questions or problems: use the Contact Us link on [cyberpet.my](https://cyberpet.my).
