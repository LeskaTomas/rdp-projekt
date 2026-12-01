# Pokročilá analýza protokolu RDP

## 1. Úvod
Protokol RDP (Remote Desktop Protocol), vyvinutý společností Microsoft, je standardním nástrojem pro vzdálenou správu a přístup k pracovním plochám v systémech Windows. Umožňuje uživatelům připojit se k vzdálenému počítači nebo serveru přes síť a pracovat s ním tak, jako by seděli přímo před ním, včetně podpory grafického rozhraní, zvuku, tiskáren a sdílení schránky.

Vzhledem ke své flexibilitě, nativní podpoře v operačních systémech Windows a masivnímu rozšíření v podnikovém sektoru je však RDP dlouhodobě jedním z nejatraktivnějších cílů pro útočníky. Přímé vystavení portu TCP/UDP 3389 do veřejného internetu představuje obrovské bezpečnostní riziko. Útočníci jej pravidelně zneužívají k počátečnímu průniku do sítí organizací (Initial Access), odkud následně šíří ransomware, provádějí exfiltraci dat nebo eskalují oprávnění.

Cílem tohoto projektu je provést hloubkovou analýzu fungování protokolu RDP, popsat jeho kritické zranitelnosti, prakticky demonstrovat vybrané útoky v izlovaném laboratorním prostředí, analyzovat síťový provoz a provést komparaci s alternativními protokoly vzdáleného přístupu.

## 2. Současný stav
Zatímco starší implementace RDP (zejména ve Windows XP / Server 2003) byly notoricky zranitelné a umožňovaly neautentizovaná spojení či slabé šifrování, moderní bezpečnostní standardy situaci výrazně posunuly.

**Network Level Authentication (NLA):** Moderní standard vyžaduje, aby se uživatel autentizoval předtím, než se vytvoří samotná RDP relace a načte přihlašovací obrazovka. Tím se drasticky snižuje útočná plocha, protože anonymní skenery nemohou snadno zneužívat zranitelnosti ve vzdáleném grafickém subsystému.

**Šifrování na úrovni TLS:** Starší proprietární RDP šifrování bylo nahrazeno standardním TLS (Transport Layer Security, dnes verze 1.2 a 1.3), což zajišťuje silnou ochranu důvěrnosti a integrity přenášených dat.

**Remote Desktop Gateway (RD Gateway) a ZTNA:** Přímé otevírání portu 3389 do internetu je dnes považováno za bezpečnostní přešlap. Doporučenou praxí je použití RD Gateway (která funguje jako reverzní proxy přes HTTPS/port 443) nebo moderních architektur Zero Trust Network Access (ZTNA), které vyžadují silnou vícefaktorovou autentizaci (MFA) před jakýmkoliv přístupem k síti.