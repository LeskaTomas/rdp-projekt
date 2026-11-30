RDP je postaven na vrstvě protokolu T.120 (odvozeno od standardů ITU-T pro konference). Komunikace probíhá primárně na TCP portu 3389 (případně UDP pro optimalizaci grafického přenosu UDP Transport).

Navázání spojení probíhá v několika fázích:

Connection Initiation: Klient naváže TCP spojení a odešle X.224 Connection Request.

Basic Settings Exchange: Výměna základních schopností a parametrů zobrazení.

Channel Connection: Inicializace virtuálních kanálů (pro tiskárny, zvuk, disky, schránku).

Security Commencement (SSL/TLS / NLA handshake): Vyjednání šifrování a volitelně ověření přes NLA.

Licensing: Ověření licencí Terminal Services / RDS.

Capabilities Exchange & Data Phase: Zahájení samotného přenosu obrazu (kódovaného pomocí RemoteFX / graphics pipeline) a vstupů z klávesnice/myši.