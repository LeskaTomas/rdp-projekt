## 5. Závěr
Projekt propojil teoretický rozbor komunikačního protokolu s reálným testováním v izolovaném laboratorním prostředí:
- **Analýza protokolu a zranitelností:** Byla popsána vrstvová struktura RDP, průběh navazování spojení a nejzávažnější vektory útoků (od slovníkových útoků přes *Man-in-the-Middle* až po kritické zranitelnosti typu *BlueKeep*).
- **Praktická laboratorní demonstrace:** Na reálném hardwaru (útočná stanice s OS Linux proti cílovému systému Windows 10 Pro) byl proveden síťový průzkum nástrojem **Nmap** a následný pokus o slovníkový útok pomocí **THC-Hydra**.
- **Ověření bezpečnostních prvků:** Praktické měření jednoznačně potvrdilo, že moderní výchozí konfigurace Windows 10 Pro s aktivním ověřováním na úrovni sítě (**CredSSP / NLA**) dokáže účinně odrazit běžné síťové útoky hrubou silou ještě před zahájením samotného ověřování hesel. Zároveň se však ukázalo, jak zásadní dopad na bezpečnost celého systému může mít nesprávná konfigurace nebo deaktivace těchto ochranných vrstev.

## 6. Hlavní přínos projektu
1. **Komplexní pohled na bezpečnost vzdáleného přístupu:** Práce neslouží pouze jako popis jednoho nástroje, ale ukazuje celý životní cyklus bezpečnostního problému – jak útočník službu v síti najde, jak analyzuje její zabezpečení, jak se ji pokusí prolomit a jak lze těmto krokům systémově bránit.
2. **Propojení teorie s praxí:** Ověření teoretických poznatků v reálném síťovém provozu přineslo hlubší pochopení toho, jak se chovají síťové pakety, šifrovací vrstvy a systémové politiky (GPO a registry Windows) při aktivní obraně proti neoprávněnému přístupu.
3. **Vzdělávací a metodická hodnota:** Vytvořená webová dokumentace představuje přehledný a reprodukovatelný studijní materiál. Díky zdokumentované síťové topologii, přesným příkazům a analýze výstupů z terminálu může projekt sloužit jako názorný návod pro testování zabezpečení RDP i jako podklad pro správce sítí při nastavování bezpečných pravidel vzdálené správy.

## 7. Seznam literatury a zdrojů

1. **MICROSOFT:** *Remote Desktop Protocol (RDP) settings and general reference*. Microsoft Learn [online]. Dostupné z: https://learn.microsoft.com/en-us/windows-server/remote/remote-desktop-services/
2. **NMAP.ORG:** *Nmap Scripting Engine (NSE) documentation: rdp-enum-encryption*. [online]. Dostupné z: https://nmap.org/nsedoc/scripts/rdp-enum-encryption.html
3. **THC-HYDRA:** *THC-Hydra: A very fast network logon cracker*. GitHub Repository [online]. Dostupné z: https://github.com/vanhauser-thc/thc-hydra
4. **MITRE ATT&CK:** *Technique T1110: Brute Force*. MITRE Corporation [online]. Dostupné z: https://attack.mitre.org/techniques/T1110/
5. **NATIONAL VULNERABILITY DATABASE:** *CVE-2019-0708 | Remote Desktop Services Remote Code Execution Vulnerability (BlueKeep)* [online]. NIST. Dostupné z: https://nvd.nist.gov/vuln/detail/CVE-2019-0708