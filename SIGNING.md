# Signing (fork builds)

Builds from this fork (`ccormier/WinToastRelay`) are signed with a **self-signed certificate** — not the upstream Microsoft Store identity (`CN=184C7048-0661-4259-8EE3-39EFE462DFBE`) and not a CA-issued certificate.

## Certificate

| | |
| --- | --- |
| Subject | `CN=ccormier.WinToastRelay` |
| SHA-1 thumbprint | `45 AA A2 D3 D9 6F 23 46 80 C5 F4 03 6D 5E EF 1C 59 53 B7 8B` |
| SHA-256 fingerprint | `42 B8 02 E0 08 B6 C2 E9 2F C8 47 6D F0 2F 9F 03 B4 C8 15 81 45 23 E6 1F 3B 46 41 B1 D1 3B 17 E2` |
| Valid until | 2036-12-06 |
| Public certificate | [`signing/WinToastRelay-fork.cer`](signing/WinToastRelay-fork.cer) in this repo, and `WinToastRelay-fork.cer` in every `WinToastRelay-msix-win-x64` build artifact |

The private key is stored only in this repository's encrypted GitHub Actions secrets (`SIGNING_PFX_BASE64` and `SIGNING_PFX_PASSWORD`) and in a private offline backup. It is not in the repository.

## Trust model

Trusting this certificate only asserts: "packages signed by this key may be installed on this machine." It does not verify anyone's identity. Only trust it if you trust this fork's builds, and verify the thumbprint matches the table above before importing.

Once trusted, any package signed with this key whose manifest `Publisher` is `CN=ccormier.WinToastRelay` — including future updates to this app — installs without additional certificate prompts. That is the normal trust-on-first-use model for sideloaded builds.

## Installing

1. Download and unzip the `WinToastRelay-msix-win-x64` artifact from a successful build.
2. Trust the public certificate (admin PowerShell):

   ```powershell
   Import-Certificate -FilePath .\WinToastRelay-fork.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
   ```

3. Install the bundle:

   ```powershell
   Add-AppxPackage -Path .\WinToastRelay_1.0.20.0_x64.msixbundle
   ```

This package uses a different identity (`ccormier.WinToastRelay`) than the Microsoft Store release, so the two can be installed side by side.
