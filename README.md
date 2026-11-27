# CyberPet downloads

CyberPet is a little alien that lives on your Windows desktop and looks after your PC. It
checks the files you download or drop on it, the links you open in your browser and the USB
drives you plug in, and tells you straight away if something looks dangerous.

**[Download the latest version](https://github.com/sincerity21/cyberpet-releases/releases/latest)**
(`CyberPetSetup-<version>.exe` under *Assets*) · [What's new](https://cyberpet.my/changelog) ·
[cyberpet.my](https://cyberpet.my)

This repository only hosts the installers. CyberPet's source code isn't public yet.

## Requirements

- Windows 10 or 11, 64-bit
- Internet access for link checks and the threat lists (they update themselves)
- Optional: ClamAV, which the installer can set up (about 500 MB). On most PCs CyberPet scans
  files with Windows Defender instead.

## Installing

1. Download `CyberPetSetup-<version>.exe` from the [latest release](https://github.com/sincerity21/cyberpet-releases/releases/latest).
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
Get-FileHash .\CyberPetSetup-<version>.exe -Algorithm SHA256
```

The result should match the release's checksum.

## Credits

CyberPet is a final year project by students of the German-Malaysian Institute:
**Sadia, Amelia, Fawwaz and Iman**.

It's built on, and gratefully uses:

| | |
|---|---|
| The desktop pet | [Godot Engine](https://godotengine.org) |
| The security agent | [Python](https://www.python.org), [FastAPI](https://fastapi.tiangolo.com), [Uvicorn](https://www.uvicorn.org), [pywebview](https://pywebview.flowrl.com), [PyInstaller](https://pyinstaller.org) and the other packages listed in `THIRD-PARTY-NOTICES.txt` |
| Virus scanning | [Microsoft Defender](https://www.microsoft.com/windows/comprehensive-security) (built into Windows) and, optionally, [ClamAV](https://www.clamav.net) by Cisco Talos |
| Threat lists | the [CERT Polska Warning List](https://cert.pl/en/warning-list/) and [HaGeZi's Threat Intelligence Feeds](https://github.com/hagezi/dns-blocklists) |
| Where links really go | [ClearURLs](https://github.com/ClearURLs/Rules) redirect rules, the [Public Suffix List](https://publicsuffix.org) and [Unicode's confusables data](https://www.unicode.org/reports/tr39/) |
| Link Guard ideas | [URLCheck](https://github.com/TrianguloY/URLCheck) by TrianguloY (CC BY 4.0), whose ideas CyberPet reimplements |
| Fonts | [Nunito](https://github.com/googlefonts/nunito) and W95FA by Alina Sava ([FontsArena](https://fontsarena.com)), both SIL Open Font License |

## Licences

CyberPet is free to download and use. The third-party software, fonts and data it includes
keep their own licences, listed in full in `THIRD-PARTY-NOTICES.txt`, which is installed
next to CyberPet and attached to each release.

Questions or problems: use the Contact Us link on [cyberpet.my](https://cyberpet.my).
