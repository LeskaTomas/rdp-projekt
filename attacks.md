# 4. Útoky

## 4.1 Typy útoků a vektorů ohrožení

Vzhledem ke složitosti a širokému rozšíření protokolu RDP v podnikovém sektoru čelí tato služba celé řadě sofistikovaných hrozeb. Útoky lze klasifikovat od síťových skenů až po hlubokou exploataci chyb v paměti:

- **Útoky hrubou silou (Brute-force) a Password Spraying:** Cílené hádání hesel či zkoušení častých hesel proti portu `3389`. Bez nasazení **NLA (Network Level Authentication)** nebo robustní politiky uzamčení účtů (*Account Lockout Policy*) jsou systémy vystaveny masivním paralelním útokům. Útočníci využívají fakt, že starší implementace nebo chybějící předautentizační vrstva umožňují zahájit proces vyjednávání relace a vygenerovat obrovské množství pokusů za minutu.

- **Kryptografické a paměťové zranitelnosti (BlueKeep - `CVE-2019-0708`, DejaBlue):** Kritické chyby typu vzdáleného spuštění kódu (**RCE - Remote Code Execution**) v subsystému RDP (*Remote Desktop Services*, dříve *Terminal Services*). Konkrétně u BlueKeep dochází k vyčerpání virtuálních kanálů a chybné správě paměti v ovladači `rdpwd.sys`. Zranitelnost umožňuje odesláním speciálně crafted (upraveného) paketu na virtuální kanál vyvolat stav *Use-After-Free*, což útočníkovi dovolí spustit libovolný kód s oprávněním `SYSTEM` zcela bez autentizace.

- **Man-in-the-Middle (MitM) a Downgrade útoky:** Pokud klient akceptuje nezabezpečená připojení nebo ignoruje varování certifikační autority, útočník v pozici *on-path* (v lokální síti) může zasáhnout do počáteční fáze X.224 handshaku. Pomocí tzv. *downgrade* techniky vynutí použití slabšího nebo žádného šifrování, podvrhne vlastní digitální certifikát a zachytí citlivé přihlašovací údaje (tzv. *credential harvesting*).

- **Zneužití relací (Session Hijacking přes `tscon.exe`):** Zneužití nativního systémového nástroje k převzetí již otevřené a odpojené relace jiného uživatele na sdíleném serveru. Útočník sice pro spuštění příkazu `tscon` potřebuje administrátorská oprávnění, avšak tento mechanismus obchází nutnost znát heslo daného uživatele a umožňuje tiché přenesení aktivního kontextu do relace útočníka.

---

## 4.2 Topologie a nástroje

- **Útočník:** Linux (Nmap, THC-Hydra)
- **Cíl:** Windows 10 Pro (`192.168.1.101`, port `3389/tcp`)
- **Testovací slovník:** `/home/martin/slovnik.txt`

<div style="clear: both; width: 100%; margin: 20px 0;">
  <img src="topologie.png" alt="Schéma laboratorní topologie" style="max-width: 100%; height: auto; display: block; margin: 0 auto;" />
</div>

---

## 4.3 Síťový průzkum a enumerace služeb (Nmap)

Před samotným pokusem o útok byl proveden síťový sken cílové stanice pomocí nástroje Nmap s využitím šetřících skriptů pro RDP.

<div style="clear: both; width: 100%; margin: 20px 0;">
  <img src="nmap.png" alt="Výsledek Nmap skenu" style="max-width: 100%; height: auto; display: block; margin: 0 auto;" />
</div>

### Analýza výstupu skenu:
- Sken potvrdil, že port `3389/tcp` (služba `ms-wbt-server`) je otevřený a dostupný.
- Skript `rdp-enum-encryption` odhalil, že bezpečnostní vrstva **CredSSP (NLA)** je ve stavu `SUCCESS`, což znamená, že cílový systém vyžaduje ověření na úrovni sítě před navázáním jakékoliv relace.
- Pomocí skriptu `rdp-ntlm-info` byla identifikována doména/pracovní skupina `OBCHOD16` a verze operačního systému **Windows 10.0.19041**.

---

## 4.4 Pokus o útok hrubou silou (THC-Hydra)

Na základě získaných informací byl spuštěn slovníkový útok nástrojem THC-Hydra proti uživatelskému účtu `obchod16` s využitím připraveného slovníku hesel.

<div style="clear: both; width: 100%; margin: 20px 0;">
  <img src="hydra.png" alt="Výsledek Hydry" style="max-width: 100%; height: auto; display: block; margin: 0 auto;" />
</div>

### Analýza průběhu útoku:
- Nástroj Hydra úspěšně zahájil útok na cílovou adresu `rdp://192.168.1.101:3389/`.
- Z důvodu aktivního NLA (jak bylo zjištěno v předchozím kroku) server odmítl standardní síťové ověřovací pokusy ještě před vyhodnocením hesel ze slovníku.
- Výsledek útoku skončil s hlášením **`0 valid password found`**, což v praxi dokazuje, že moderní výchozí zabezpečení Windows 10 Pro efektivně chrání službu RDP před neautorizovaným hádáním hesel ze síťového rozhraní.