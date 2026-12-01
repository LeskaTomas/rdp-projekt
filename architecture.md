# 3. Architektura protokolu RDP

Protokol RDP (Remote Desktop Protocol) je navržen jako vysoce flexibilní, multi-kanálový aplikační protokol spadající do síťové vrstvy nad transportními protokoly **TCP a UDP (standardně využívající port 3389)**. Jeho architektura je modulární a historicky vychází ze standardů ITU-T T.120 pro multi-bodové konference. Následující podkapitoly popisují jednotlivé vrstvy a mechanismy fungování protokolu.

## 3.1 Síťová a transportní vrstva
* **TCP / UDP 3389:** Původní implementace RDP spoléhala výhradně na protokol TCP, který zajišťuje spolehlivé, sekvenční a bezchybné doručení paketů. Moderní verze RDP implementují také **UDP Transport extension** (*UDP-based transport*), jenž slouží k dynamické optimalizaci přenosu grafických dat a zvuku v nestabilních či vysokolatentních sítích. Využití UDP snižuje latenci při vykreslování dynamického obsahu (např. přehrávání videa nebo rychlý pohyb oken) a obchází případné zdržení způsobené TCP retransmisemi.

## 3.2 Vrstva X.224 a MCS (Multipoint Communication Service)
* **Enkapsulace a multiplexování:** RDP data jsou před odesláním enkapsulována do paketů protokolu **X.224** (který zajišťuje správu spojení a opravné funkce) a následně předána vrstvě **MCS**. 
* **Virtuální kanály:** MCS vrstva plní klíčovou roli multiplexování – umožňuje sdílet jediné fyzické síťové spojení mezi desítkami nezávislých logických toků dat, tzv. **virtuálních kanálů** (např. pro přesměrování schránky, tiskáren, audia nebo dynamických USB zařízení).

## 3.3 Zabezpečení a šifrování
Bezpečnostní vrstva RDP zajišťuje utajení komunikace, integritu dat a autentizaci účastníků:
* **TLS / SSL handshake:** Moderní implementace RDP plně spoléhají na standardní **TLS (Transport Layer Security verze 1.2 nebo 1.3)**. Tím došlo k úplnému nahrazení historicky zastaralých a zranitelných proprietárních šifrovacích metod (RC4).
* **NLA (Network Level Authentication):** Klíčový bezpečnostní prvek, který vynucuje ověření totožnosti uživatele (prostřednictvím protokolu *CredSSP* – *Credential Security Support Provider*, Kerberos či NTLM) na transportní vrstvě **předtím**, než server alokuje systémové prostředky pro vytvoření grafické relace a vykreslení přihlašovací obrazovky. Tím se efektivně eliminují útoky typu DoS vyčerpáním zdrojů a anonymní skenování zranitelností grafického subsystému.

## 3.4 Fáze navázání RDP spojení (Connection Sequence)
Navázání stabilní interaktivní RDP relace probíhá v deterministické posloupnosti kroků:
1. **Connection Initiation:** Klient naváže transportní spojení a odešle X.224 Connection Request na port `3389`.
2. **Basic Settings Exchange:** Oboustranná výměna základních schopností, verzí protokolu a podporovaných parametrů zobrazení.
3. **Security Handshake & NLA:** Probíhá vyjednání šifrovacích algoritmů, ověření digitálního certifikátu serveru a případný NLA proces (CredSSP autentizace).
4. **Licensing:** Server ověří platnost klientských či síťových licencí RDS (*Remote Desktop Services*).
5. **Capabilities Exchange:** Synchronizace detailních parametrů – rozlišení obrazovky, barevná hloubka, kompresní algoritmy a registrace aktivních virtuálních kanálů.
6. **Data Phase:** Zahájení plnohodnotné interaktivní relace zahrnující přenos grafických bloků (Graphics Pipeline), zpracování vstupů z klávesnice/myši a správu provozu virtuálních kanálů.