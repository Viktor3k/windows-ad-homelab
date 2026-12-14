# windows-ad-homelab

Windows Server 2022 Active Directory home lab: AD DS, DNS, DHCP, GPO and PowerShell reporting scripts

## O projekcie

Projekt home lab służący do praktycznej nauki administrowania środowiskiem Windows Server 2022, usługami katalogowymi Active Directory oraz automatyzacji zadań administracyjnych w PowerShell.

## Środowisko

- **DC01** — Windows Server 2022 (2 vCPU / 4 GB RAM), kontroler domeny.
- **Domena:** `lab.local`
- **Usługi na DC01:** AD DS, DNS oraz Global Catalog.
- **DHCP:** serwer DHCP autoryzowany w Active Directory, zakres adresów `192.168.10.100-200`.
- **WS01** — Windows 11, adres `192.168.10.100` przydzielony przez DHCP, komputer dołączony do domeny `lab.local`.

## Group Policy

Skonfigurowano zasadę GPO blokującą dostęp do Panelu sterowania dla jednostki organizacyjnej (OU) **Pracownicy**. Działanie zasady zweryfikowano na stacji WS01.

## Skrypty PowerShell

Repozytorium obejmuje cztery skrypty PowerShell generujące raporty w formacie CSV:

- `Get-ADUserReport.ps1` — raport użytkowników Active Directory.
- `Get-DhcpLeaseReport.ps1` — raport dzierżaw adresów DHCP.
- `Get-GpoReport.ps1` — raport zasad Group Policy.
- `Test-LabHealth.ps1` — test stanu i dostępności usług laboratorium.

## Uwagi

Repozytorium nie zawiera żadnych haseł ani danych uwierzytelniających.
