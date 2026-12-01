## Srovnání RDP s ostatními protokoly pro vzdálený přístup
Následující tabulka porovnává RDP s dalšími běžnými protokoly pro správu na dálku:

| Vlastnost | RDP (Remote Desktop Protocol) | SSH (Secure Shell) | VNC (Virtual Network Computing) | SPICE (Simple Protocol for Independent Computing Environments) |
| :--- | :--- | :--- | :--- | :--- |
| **Výchozí port** | TCP/UDP 3389 | TCP 22 | TCP 5900+ | TCP/UDP 5900+ |
| **Primární účel** | Plná grafická plocha Windows | Příkazový řádek / tunelování | Multiplatformní sdílení plochy | Virtuální stroje (KVM/QEMU) |
| **Nativní šifrování** | Ano (TLS 1.2 / 1.3) | Ano (SSH klíče / šifry) | Volitelné / závislé na VNC serveru | Ano (SSL/TLS přes SpiceProxy) |
| **Autentizace** | Heslo, NLA, Smart Card | Klíče SSH, hesla, Kerberos | VNC heslo (často slabé) | PAM, Kerberos, X.509 certifikáty |
| **Útočná plocha** | Střední až vysoká (komplexní kód) | Nízká (stabilní, minimalizovaný kód) | Vysoká (často slabé výchozí nastavení) | Nízká až střední |

### 1. RDP vs. SSH 
* **Filozofie přístupu:** RDP je od základu stavěno jako systém pro přenos **plnohodnotného grafického prostředí Windows** (GUI). Naopak SSH (Secure Shell) slouží primárně pro **textový příkazový řádek** (CLI), a to zejména na Unixových / Linuxových systémech (i když existují nástroje jako OpenSSH pro Windows).
* **Bezpečnost a náročnost:** SSH má minimální útočnou plochu, protože jeho kódová základna je velmi střídmá a stabilní. RDP je mnohem komplexnější (zpracovává bitmapy, zvuk, schránku, tiskárny), což v historii vedlo k řadě závažných zranitelností (např. BlueKeep). SSH je proto z podstaty bezpečnější a méně náchylné k chybám.

### 2. RDP vs. VNC 
* **Způsob přenosu obrazu:** VNC (Virtual Network Computing) funguje na poměrně primitivním principu – v podstatě přenáší neustále se měnící screenshoty obrazovky (bitmapové bloky) jako sérii obrázků. RDP je mnohem chytřejší; posílá příkazy vysoké úrovně (např. „nakresli okno“, „vykresli text“) a využívá moderní kompresi a hardwarovou akceleraci (RemoteFX / H.264).
* **Výkon:** Díky tomu je RDP nesrovnatelně plynulejší a má menší nároky na přenosové pásmo (bandwidth) než klasické VNC, které při pomalém připojení nepříjemně laguje.

### 3. RDP vs. SPICE 
* **Určení:** Zatímco RDP je univerzální standard pro Windows servery a stanice (jak fyzické, tak virtuální), protokol **SPICE** byl navržen primárně pro správu virtuálních strojů běžících na open-source hypervizorech (KVM / QEMU / Proxmox / oVirt).
* **Vlastnosti:** SPICE si bere z RDP to nejlepší – podporuje USB zařízení, plynulý přenos videa a dynamickou kompresi, ale jeho nativní nasazení mimo linuxový svět virtualizace není tak běžné jako u RDP.

### Shrnutí pro praxi:
* Pro **správu Windows serverů** je RDP bezkonkurenční volbou, ale vyžaduje přísný hardening (zapnuté NLA, použití RD Gateway, žádný přímý přístup do internetu).
* Pro **správu Linuxu** je standardem **SSH**.
* Pro **sdílení plochy napříč platformami** bez nutnosti řešit licence Windows se v praxi často sahá po VNC nebo moderních nástrojích třetích stran.



