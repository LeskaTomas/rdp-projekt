# Pokročilá analýza protokolu RDP

## 1. Úvod
SIP – WebRTC gateway: Kombinace prohlížeč (Chrome/Firefox) × kodek (Opus/G.711) k ověření end-to-end

Projektová technická dokumentace • Varianta 3

Zdrojový repozitář: LeskaTomas/SIP-WebRTC-gateway

Cílem tohoto projektu je návrh, realizace a experimentální ověření komunikační brány propojující moderní webové prostředí založené na technologii WebRTC (Web Real-Time Communication) s klasickou IP telefonií postavenou na protokolu SIP (Session Initiation Protocol). Konkrétně je práce zaměřena na variantu 3, která zkoumá kombinaci dvou hlavních webových prohlížečů (Google Chrome a Mozilla Firefox) a dvou klíčových zvukových kodeků (Opus a G.711 $\mu$-law / PCMU) za účelem ověření plnohodnotného přenosu hlasu end-to-end mezi webovým klientem a standardním softwarovým VoIP telefonem.Ověření funkčnosti není postaveno pouze na subjektivním poslechu, nýbrž na objektivní analýze síťového provozu (soubory PCAP ve Wiresharku) a telemetrických statistik z rozhraní WebRTC (getStats / CSV exporty). Hlavním sledovaným aspektem je korektní vyjednávání parametrů relace (SDP offer/answer), přiřazení dynamických a statických typů užitečného zatížení (Payload Type), průchod mediálních toků bez nežádoucího transkódování na ústředně a stabilita přenosu z hlediska datového toku, ztrátovosti paketů a rozptylu zpoždění (jitteru).

## 2. Současný stav
Zatímco starší implementace RDP (zejména ve Windows XP / Server 2003) byly notoricky zranitelné a umožňovaly neautentizovaná spojení či slabé šifrování, moderní bezpečnostní standardy situaci výrazně posunuly.

**Network Level Authentication (NLA):** Moderní standard vyžaduje, aby se uživatel autentizoval předtím, než se vytvoří samotná RDP relace a načte přihlašovací obrazovka. Tím se drasticky snižuje útočná plocha, protože anonymní skenery nemohou snadno zneužívat zranitelnosti ve vzdáleném grafickém subsystému.

**Šifrování na úrovni TLS:** Starší proprietární RDP šifrování bylo nahrazeno standardním TLS (Transport Layer Security, dnes verze 1.2 a 1.3), což zajišťuje silnou ochranu důvěrnosti a integrity přenášených dat.

**Remote Desktop Gateway (RD Gateway) a ZTNA:** Přímé otevírání portu 3389 do internetu je dnes považováno za bezpečnostní přešlap. Doporučenou praxí je použití RD Gateway (která funguje jako reverzní proxy přes HTTPS/port 443) nebo moderních architektur Zero Trust Network Access (ZTNA), které vyžadují silnou vícefaktorovou autentizaci (MFA) před jakýmkoliv přístupem k síti.
