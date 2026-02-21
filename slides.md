## Das Szenario

- Du kommst nach einem langen Wochenende ins Büro.
- PC hochgefahren, Browser geöffnet.
- In der Adressleiste tippst du:
  ```
  https://www.google.de
  ```

**Was passiert jetzt – auf Netzwerkebene?**

> Spoiler: Bevor auch nur ein HTTP-Paket 'rausgeht passiert eine Menge

---

## Unsere Netzwerk-Konfiguration heute

Alle folgenden Slides benutzen diese festen Werte:

| Was | Wert |
|---------------------------|-------------------------|
| Eigene IP                 | `192.168.1.42`          |
| Eigene MAC                | `AA:BB:CC:DD:EE:FF`     |
| Subnetzmaske              | `255.255.255.0` (`/24`) |
| Default Gateway\n(Router) | `192.168.1.1`           |
| Router-MAC                | `11:22:33:44:55:66`     |
| DNS-Server                | `192.168.1.1`           |
| Google-IP                 | `142.250.185.67`        |

![basic setup](./assets/01_basis.svg)

---

## Schritt 1: Der Browser fragt das OS

Der Browser kennt keine IP-Adressen – das ist Aufgabe des Betriebssystems.

```c
getaddrinfo("www.google.de", "443", &hints, &result);
// früher: gethostbyname("www.google.de")
```

Das OS prüft der Reihe nach:

1. **hosts-Datei** – `/etc/hosts` (Linux) / `C:\Windows\System32\drivers\etc\hosts`
2. **DNS-Cache** – nach dem Wochenende: leer (TTL abgelaufen)
3. Also → **DNS-Anfrage nötig**

![basic setup](./assets/01_basis.svg)

---

## Schritt 2: Netzwerk-Konfiguration lesen

Das OS liest seine Konfiguration (gesetzt per DHCP oder statisch).

**Ziel der DNS-Anfrage:** DNS-Server `192.168.1.1`

**Problem:** Die MAC-Adresse des Routers (`192.168.1.1`) ist unbekannt –
ohne sie kann kein Ethernet-Frame adressiert werden!

→ Wir brauchen zuerst die MAC dazu senden wir unser erstes Paket mit **ARP**.

![arp request](./assets/02_arp_request.svg)

---

## Schritt 3: ARP – Wer bist du, Gateway?

**ARP** (Address Resolution Protocol) löst IP-Adressen in MAC-Adressen auf –
aber nur **im lokalen Netz**.

Das OS schickt einen Broadcast: *"Wer hat `192.168.1.1`? Meldet euch bei `AA:BB:CC:DD:EE:FF`!"*

![arp request](./assets/02_arp_request.svg)

---

## Paket 1: ARP Request

```
┌─────────────────────────────────────────────────────┐
│ ETHERNET                                            │
│   Ziel-MAC:   FF:FF:FF:FF:FF:FF  ← Broadcast        │
│   Sender-MAC: AA:BB:CC:DD:EE:FF  ← wir              │
│   EtherType:  0x0806  (ARP)                         │
├─────────────────────────────────────────────────────┤
│ ARP-PAYLOAD                                         │
│   Operation:  1 (Request)                           │
│   Sender-MAC: AA:BB:CC:DD:EE:FF                     │
│   Sender-IP:  192.168.1.42                          │
│   Ziel-MAC:   00:00:00:00:00:00  ← unbekannt        │
│   Ziel-IP:    192.168.1.1                           │
└─────────────────────────────────────────────────────┘
```

> ARP hat keinen IP-Header – es arbeitet direkt auf Ethernet (OSI Layer 2).

![arp request](./assets/02_arp_request.svg)

---

## Paket 2: ARP Reply

Der Router antwortet direkt an uns (Unicast):

```
┌─────────────────────────────────────────────────────┐
│ ETHERNET                                            │
│   Ziel-MAC:   AA:BB:CC:DD:EE:FF  ← wir              │
│   Sender-MAC: 11:22:33:44:55:66  ← Router           │
│   EtherType:  0x0806  (ARP)                         │
├─────────────────────────────────────────────────────┤
│ ARP-PAYLOAD                                         │
│   Operation:  2 (Reply)                             │
│   Sender-MAC: 11:22:33:44:55:66                     │
│   Sender-IP:  192.168.1.1                           │
│   Ziel-MAC:   AA:BB:CC:DD:EE:FF                     │
│   Ziel-IP:    192.168.1.42                          │
└─────────────────────────────────────────────────────┘
```

OS speichert im ARP-Cache: `192.168.1.1 → 11:22:33:44:55:66`

![arp reply](./assets/02_arp_reply.svg)

---

## Die Schichten – einmal grundsätzlich

Ab jetzt gilt für **jedes Paket** dasselbe Prinzip.
Jede Schicht fügt ihren eigenen Header hinzu:

```
┌──────────────────────────────────────────────────┐
│ APP     Was wird übertragen?  (DNS / HTTP / ...) │
├──────────────────────────────────────────────────┤
│ TRANS.  Wie zuverlässig?      (TCP / UDP)        │
│         Quellport → Zielport                     │
├──────────────────────────────────────────────────┤
│ IP      Wohin im Internet?    (IP)               │
│         Quell-IP → Ziel-IP          (ARP)        │
├──────────────────────────────────────────────────┤
│ ETH     Wohin im LAN?         (MAC)              │
│         Sender-MAC → Ziel-MAC                    │
└──────────────────────────────────────────────────┘
```

> **Merke:** Die Ethernet-Ziel-MAC ist immer der nächste Hop (Router) –
> nicht die IP-Zieladresse des Endgeräts irgendwo im Internet!

---

## Ethernet: Was steckt dahinter?

**Ethernet** (IEEE 802.3) ist der Standard für kabelgebundene LANs.

```
┌──────────┬──────────┬──────────┬──────────────┬──────────┐
│ Ziel-MAC │ Send-MAC │EtherType │   Payload    │   FCS    │
│  6 Byte  │  6 Byte  │  2 Byte  │ 46–1500 Byte │  4 Byte  │
└──────────┴──────────┴──────────┴──────────────┴──────────┘
```

- **MAC-Adresse**: 48 Bit, weltweit eindeutig, in der NIC eingebrannt
  - Erste 3 Byte = Hersteller (OUI), letzte 3 Byte = Gerätenummer
- **EtherType**: `0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6
- **FCS**: CRC-Prüfsumme zur Fehlererkennung
- **MTU**: max. 1500 Byte Payload – größere Pakete werden fragmentiert

> Switches vermitteln anhand von MACs (Layer 2) – Router anhand von IPs (Layer 3).

Note:
VLANs
```
┌──────────┬──────────┬──────────┬──────────┬──────────────┬──────────┐
│ Ziel-MAC │ Send-MAC │  0x8100  │ VLAN-Tag │   EtherType  │ Payload  │
│  6 Byte  │  6 Byte  │  2 Byte  │  2 Byte  │    2 Byte    │   ...    │
└──────────┴──────────┴──────────┴──────────┴──────────────┴──────────┘
```
---

## Vom LAN ins Internet: DSL & PPPoE

Der Router empfängt unseren Frame und leitet ihn ins Internet weiter.
Zwischen Router und Provider läuft **kein Ethernet** mehr:

```
PC ──[Ethernet]──► Router ──[DSL/PPPoE]──► Provider ──► Internet
```

- **DSL**: moduliert Daten auf die Telefonleitung (parallel zu Sprache, getrennt per Splitter)
- **PPPoE**: baut eine logische Verbindung zum Provider auf – mit Login und IP-Zuweisung
- Der Router erhält eine **öffentliche IP** vom Provider (z.B. `93.184.12.x`)
- **NAT**: Die interne IP `192.168.1.42` wird durch die öffentliche IP ersetzt

> Für uns transparent – unser IP-Paket kommt auf der anderen Seite wieder raus.

---

## Schritt 4: DNS-Anfrage

Das OS kennt jetzt die Router-MAC. Es baut das DNS-Paket –
von oben nach unten durch alle Schichten:

---

## Paket 3: DNS Query

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: AA:BB:CC:DD:EE:FF  ← wir              │
│   Ziel-MAC:   11:22:33:44:55:66  ← Router           │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Protokoll:  17 (UDP)                               │
│   Quell-IP:   192.168.1.42       ← wir              │
│   Ziel-IP:    192.168.1.1        ← DNS-Server       │
├──────────────────────────────────────────────────────┤
│ UDP                                                  │
│   Quellport:  54321  ← zufällig (ephemeral, >1023)  │
│   Zielport:   53     ← DNS (fest)                   │
├──────────────────────────────────────────────────────┤
│ DNS                                                  │
│   Query: www.google.de  Typ: A  (IPv4-Adresse)      │
│   Flags: Recursion Desired                           │
└──────────────────────────────────────────────────────┘
```

> Warum UDP? DNS-Anfragen sind klein, kein Verbindungsaufbau nötig.
> Bei großen Antworten (z.B. DNSSEC) wechselt DNS auf TCP.

---

## DNS rekursiv: Der Resolver arbeitet

Der Router (als Resolver) fragt im Internet weiter – wir warten:

```
Router  →  Root-Nameserver (.)          „Wer kennt .de?"
        →  TLD-Nameserver  (.de)         „Wer kennt google.de?"
        →  Auth. Nameserver (google.de)  „Welche IP hat www?"
        ←  Antwort: 142.250.185.67
```

---

## Paket 4: DNS Response

Die Antwort kommt zurück – gleicher Stack, Richtung umgekehrt:

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: 11:22:33:44:55:66  ← Router           │
│   Ziel-MAC:   AA:BB:CC:DD:EE:FF  ← wir              │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Quell-IP:   192.168.1.1        ← DNS-Server       │
│   Ziel-IP:    192.168.1.42       ← wir              │
├──────────────────────────────────────────────────────┤
│ UDP                                                  │
│   Quellport:  53     ← DNS                          │
│   Zielport:   54321  ← unser ephemeral Port         │
├──────────────────────────────────────────────────────┤
│ DNS                                                  │
│   Answer: www.google.de → 142.250.185.67            │
│   TTL: 300 Sekunden (5 Minuten)                      │
└──────────────────────────────────────────────────────┘
```

`getaddrinfo()` gibt `142.250.185.67` zurück. DNS-Cache gespeichert ✓

---

## Schritt 5: TCP-Verbindung aufbauen

HTTPS läuft über **TCP** auf Port **443**.
TCP ist verbindungsorientiert → erst der **3-Way-Handshake**.

```
PC  →  [SYN]      →  Google
PC  ←  [SYN-ACK]  ←  Google
PC  →  [ACK]      →  Google
           ✓ Verbindung steht
```

**Warum TCP statt UDP?**
→ Webseiten müssen vollständig und in der richtigen Reihenfolge ankommen.

---

## Paket 5: TCP SYN

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: AA:BB:CC:DD:EE:FF  ← wir              │
│   Ziel-MAC:   11:22:33:44:55:66  ← Router           │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Quell-IP:   192.168.1.42       ← wir              │
│   Ziel-IP:    142.250.185.67     ← Google           │
├──────────────────────────────────────────────────────┤
│ TCP                                                  │
│   Quellport:  52341  ← zufällig (ephemeral)         │
│   Zielport:   443    ← HTTPS (fest)                 │
│   Seq-Nr:     1000   ← zufällig gewählt (ISN)       │
│   Flags:      SYN                                    │
└──────────────────────────────────────────────────────┘
```

---

## Paket 6: TCP SYN-ACK

Google antwortet – Richtung umgekehrt, Ports getauscht:

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: 11:22:33:44:55:66  ← Router           │
│   Ziel-MAC:   AA:BB:CC:DD:EE:FF  ← wir              │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Quell-IP:   142.250.185.67     ← Google           │
│   Ziel-IP:    192.168.1.42       ← wir              │
├──────────────────────────────────────────────────────┤
│ TCP                                                  │
│   Quellport:  443    ← Google                       │
│   Zielport:   52341  ← wir                          │
│   Seq-Nr:     5000   ← Googles ISN                  │
│   Ack-Nr:     1001   ← unsere Seq-Nr + 1            │
│   Flags:      SYN, ACK                               │
└──────────────────────────────────────────────────────┘
```

---

## Paket 7: TCP ACK

Wir bestätigen – Verbindung steht:

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: AA:BB:CC:DD:EE:FF  ← wir              │
│   Ziel-MAC:   11:22:33:44:55:66  ← Router           │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Quell-IP:   192.168.1.42       ← wir              │
│   Ziel-IP:    142.250.185.67     ← Google           │
├──────────────────────────────────────────────────────┤
│ TCP                                                  │
│   Quellport:  52341                                  │
│   Zielport:   443                                    │
│   Seq-Nr:     1001                                   │
│   Ack-Nr:     5001   ← Googles Seq-Nr + 1           │
│   Flags:      ACK                                    │
└──────────────────────────────────────────────────────┘
```

TCP-Verbindung aufgebaut: Pakete kommen an, Reihenfolge gesichert ✓

---

## Schritt 6: TLS – kurze Erwähnung

Wir nutzen `https://` – nach dem TCP-Handshake folgt ein **TLS-Handshake**:
Browser und Server einigen sich auf Verschlüsselung, der Server beweist seine Identität per Zertifikat.

> Kein Fokus heute – wichtig nur: ab hier sind alle HTTP-Daten verschlüsselt.
> Am Schichten-Prinzip ändert sich nichts: TLS sitzt zwischen HTTP und TCP.

---

## Schritt 7: HTTP GET

Endlich schickt der Browser die eigentliche Anfrage.

---

## Paket 8: HTTP GET Request

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: AA:BB:CC:DD:EE:FF  ← wir              │
│   Ziel-MAC:   11:22:33:44:55:66  ← Router           │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Quell-IP:   192.168.1.42       ← wir              │
│   Ziel-IP:    142.250.185.67     ← Google           │
├──────────────────────────────────────────────────────┤
│ TCP                                                  │
│   Quellport:  52341                                  │
│   Zielport:   443    ← HTTPS                        │
│   Flags:      PSH, ACK                               │
├──────────────────────────────────────────────────────┤
│ HTTP  (via TLS verschlüsselt)                        │
│   GET / HTTP/1.1                                     │
│   Host: www.google.de                                │
│   Accept: text/html,...                              │
└──────────────────────────────────────────────────────┘
```

---

## Paket 9: HTTP Response

Google antwortet – gleicher Stack, Richtung umgekehrt:

```
┌──────────────────────────────────────────────────────┐
│ ETHERNET                                             │
│   Sender-MAC: 11:22:33:44:55:66  ← Router           │
│   Ziel-MAC:   AA:BB:CC:DD:EE:FF  ← wir              │
│   EtherType:  0x0800  (IPv4)                         │
├──────────────────────────────────────────────────────┤
│ IP                                                   │
│   Quell-IP:   142.250.185.67     ← Google           │
│   Ziel-IP:    192.168.1.42       ← wir              │
├──────────────────────────────────────────────────────┤
│ TCP                                                  │
│   Quellport:  443                                    │
│   Zielport:   52341                                  │
│   Flags:      PSH, ACK                               │
├──────────────────────────────────────────────────────┤
│ HTTP  (via TLS verschlüsselt)                        │
│   HTTP/1.1 200 OK                                    │
│   Content-Type: text/html                            │
│   [HTML-Body – verteilt auf mehrere TCP-Segmente]    │
└──────────────────────────────────────────────────────┘
```

TCP setzt alle Segmente in der richtigen Reihenfolge zusammen → Browser rendert ✓

---

## Alle Pakete auf einen Blick

| # | Paket | Eth Src→Dst | IP Src→Dst | Port Src→Dst |
|---|---|---|---|---|
| 1 | ARP Request | wir → **Broadcast** | – | – |
| 2 | ARP Reply | Router → wir | – | – |
| 3 | DNS Query | wir → Router | `.42` → `.1` | `54321 → 53` |
| 4 | DNS Response | Router → wir | `.1` → `.42` | `53 → 54321` |
| 5 | TCP SYN | wir → Router | `.42` → Google | `52341 → 443` |
| 6 | TCP SYN-ACK | Router → wir | Google → `.42` | `443 → 52341` |
| 7 | TCP ACK | wir → Router | `.42` → Google | `52341 → 443` |
| 8 | HTTP GET | wir → Router | `.42` → Google | `52341 → 443` |
| 9 | HTTP Response | Router → wir | Google → `.42` | `443 → 52341` |

---

## OSI vs. TCP/IP

```
OSI-Modell           TCP/IP-Modell      Beispiele in unserer Story
──────────────────────────────────────────────────────────────────
7  Anwendung    ┐
6  Darstellung  ├─→  Anwendung    →  HTTP, DNS  (+ TLS)
5  Sitzung      ┘
4  Transport    ──→  Transport    →  TCP (Pakete 5–9), UDP (Pakete 3–4)
3  Vermittlung  ──→  Internet     →  IP, Routing, NAT
2  Sicherung    ┐                →  Ethernet-Frames (alle Pakete), ARP
1  Bitübertrag. ┴─→  Netzzugang  →  Kabel, DSL-Signal
```

OSI ist das **Lehrmodell** – TCP/IP ist das, was **wirklich implementiert** ist.

---

## Fragen?

**Was haben wir heute gesehen:**

- Jedes Paket trägt **immer alle Schichten**: HTTP → TCP/UDP → IP → Ethernet
- **Ethernet-Ziel-MAC** ist immer der Router – nicht das Endziel irgendwo im Internet
- **ARP** löst IP → MAC auf (nur lokal, kein IP-Header)
- **DNS** löst Namen → IP auf (UDP, Port 53)
- **TCP** sichert die Verbindung (3-Way-Handshake, Sequenznummern)
- **HTTP** ist die eigentliche Nutzlast – ganz oben im Stack